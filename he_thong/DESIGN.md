# he_thong: thiết kế hệ sinh thái agent (bản nháp 2026-12-12)

Trạng thái: **đang thiết kế, chưa viết code.** Chi tiết cũ về tool shell, ngân sách context, hồ sơ từng máy và thử nghiệm nằm ở
`notes_shell_va_may.md`.

## 1. Ý chính

Ba từ, ba thứ khác nhau:

- **Harness + LLM = agent.** Harness là vòng lặp điều khiển một LLM: dựng context, gọi LLM, chạy lời gọi tool, giữ các trần.
- **Agent** là một harness đang chạy với một system prompt, một danh sách tool và một LLM.
- **`he_thong` không phải agent.** Nó là hệ sinh thái chứa các agent, nên chứa cả harness, cùng mọi thứ agent dùng chung: sổ
  agent, cổng MCP, các endpoint LLM, log, và Web UI để quản lý tất cả.

Về agent:

- Agent có thể gọi sub agent.
- Mỗi agent có một system prompt riêng theo chức năng.
- Agent có thể gọi MCP.
- MCP dùng chung cho mọi agent.

Harness chỉ có một vòng lặp và ba nguồn việc: LLM, MCP, sub agent. Mọi khả năng khác (shell, Python, Kling, `nhan_vat`) đi vào
qua MCP, không nằm trong harness.

## 2. Các khối

```mermaid
flowchart TB
    U["Web UI, dòng lệnh"]:::code --> API

    subgraph HT["he_thong"]
        API["API"]:::code
        R[("Sổ agent<br/>file Markdown")]:::data
        E[("Endpoint LLM<br/>+ phương ngữ")]:::data
        subgraph AG["Một phiên chạy"]
            A["Agent gốc<br/>harness + system prompt A"]:::code
            B["Sub agent<br/>harness + system prompt B"]:::code
            A -- "call_agent" --> B
        end
        P["Cổng MCP<br/>một bộ kết nối dùng chung"]:::code
        C["Gói OpenAI client"]:::code
        G[("Log JSONL")]:::data
        API --> R
        API --> E
        API --> AG
        API --> P
        R --> AG
        A --> P
        B --> P
        A --> C
        B --> C
        E --> C
        AG -.-> G
    end

    C <--> L["Phần mềm host LLM<br/>vLLM, oMLX, Ollama, llama.cpp"]:::model
    P --> S1["MCP server: shell"]:::code
    P --> S2["MCP server khác"]:::code

    classDef code fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef model fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef data fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```

| Khối | Thuộc về | Là gì |
|---|---|---|
| Harness (vòng agent) | agent | Một hàm duy nhất, dùng cho agent gốc lẫn sub agent. Không giữ trạng thái ngoài một lần chạy (mục 4) |
| Sổ agent | `he_thong` | Các file Markdown định nghĩa agent; nạp, kiểm, nạp lại khi file đổi (mục 3) |
| Cổng MCP | `he_thong` | Giữ kết nối tới các MCP server, dùng chung cho mọi agent (mục 6) |
| Gói OpenAI client | `he_thong` | Gọi `/v1/chat/completions` có `tools`; khác biệt giữa các phần mềm host nằm trong phương ngữ (mục 7.1) |
| Endpoint | `he_thong` | Danh sách địa chỉ LLM dùng được |
| Log | `he_thong` | JSONL chỉ ghi thêm, một dòng một sự kiện (mục 8) |
| API và Web UI | `he_thong` | Nơi tạo agent, thêm MCP, khai endpoint, chạy và theo dõi (mục 11) |

Thứ tự phụ thuộc: harness chỉ biết ba thứ nó được trao lúc chạy (một định nghĩa agent, cổng MCP, gói client). Nó không biết
có Web UI, không biết file nằm ở đâu, không tự mở kết nối nào.

## 3. Agent

Một agent là một bản ghi cấu hình cộng với vòng lặp chung.

| Trường | Ý nghĩa |
|---|---|
| `name` | Tên để agent khác gọi |
| `description` | Một hai câu, là thứ agent cha đọc để quyết định có gọi hay không |
| `system_prompt` | Lời vai theo chức năng, mỗi agent một bản riêng |
| `mcp_tools` | Tool MCP agent này thấy, khai rõ từng tên hoặc `<server>__*`; để trống là không thấy tool nào |
| `sub_agents` | Agent nào nó được gọi; để trống là không gọi ai |
| `max_steps` | Trần số lượt gọi LLM của một lần chạy |

Thêm agent mới là thêm một bản ghi, không sửa code.

### 3.1 File Markdown của agent

Mỗi agent một file Markdown (đã chốt 2026-12-12): phần đầu là các trường ở bảng trên, thân file là system prompt.

**Định dạng** (đề xuất, chưa chạy)

- Phần đầu là YAML frontmatter giữa hai dòng `---`, chứa đúng các trường ở bảng trên. Không có trường `model`: mọi agent dùng
  chung một model.
- `name` và `description` bắt buộc. `mcp_tools`, `sub_agents` là danh sách, vắng nghĩa là rỗng. `max_steps` vắng thì lấy mặc
  định của phiên.
- Tên agent: 2-50 ký tự, chỉ chữ thường, số và `_`. Tên file là `<name>.md`. Tên cấm: `main`, `self`, `system`, `user`, `model`,
  `tool`, `default`.
- `description` viết kiểu "dùng khi nào", một hai câu. Đây là thứ duy nhất agent cha thấy về agent này.
- Thân file được dùng **nguyên văn** làm system prompt. Không có biến thay thế, không chèn file khác.
- Dữ liệu đổi theo lần chạy (ngày, thư mục, mã phiên) không nằm trong file: harness đặt vào message `user` đầu tiên. Lý do là
  giữ system prompt cố định để dùng lại prefix cache (mục 7.1).

Dạng này theo các harness mà `micro_harness` đã đọc source (Pi, Qwen Code đều dùng frontmatter YAML với `name`, `description`,
danh sách tool, thân là prompt). `micro_harness` là một đề tài nghiên cứu, chưa có code chạy, nên đây là tiền lệ của bên thứ
ba chứ không phải kết quả đo.

**Kiểm khi nạp** (đề xuất)

`he_thong` nạp mọi file agent và kết nối MCP trước khi chạy, rồi kiểm. Sai một file thì **dừng, không chạy**, và báo đủ mọi lỗi
một lần. Không bỏ qua im lặng file hỏng: thiếu một agent sẽ lộ ra giữa chừng như một lời gọi `call_agent` thất bại, khó tìm
nguyên nhân hơn nhiều.

| Kiểm | Kết quả khi sai |
|---|---|
| Frontmatter đọc được; `name`, `description` có và không rỗng | lỗi |
| Trường lạ trong frontmatter | lỗi (bắt lỗi gõ sai tên trường) |
| `name` hợp lệ, khớp tên file, không trùng, không thuộc tên cấm | lỗi |
| Thân file không rỗng | lỗi; chưa ai đo Qwen4 xử lý system prompt rỗng ra sao |
| Mọi mục trong `mcp_tools` khớp ít nhất một tool có thật trên cổng MCP | lỗi |
| Mọi mục trong `sub_agents` là một agent có thật, không phải chính nó | lỗi |
| Đồ thị gọi giữa các agent không có vòng, và không sâu quá `max_depth` | lỗi |
| System prompt cộng schema tool vượt 4.000 token | cảnh báo; con số là suy luận của `micro_harness`, chưa đo |

Lúc chạy vẫn giữ hai chốt: trần độ sâu, và từ chối lời gọi tới tool không nằm trong `mcp_tools` của agent.

Luật cho thân file, rút từ KB `ctx_v_shape` (trả lời ngày 2026-12-12). KB đo độ dài context, vị trí, ngôn ngữ và loại nhiệm vụ;
KB **không** đo phong cách viết prompt, nên chỉ những dòng ghi "đã đo" mới là luật có số liệu.

| Luật | Căn cứ |
|---|---|
| Không viết ví dụ lời gọi tool dạng chữ trong thân file. Tool chỉ đến với model qua `tools` của API | Đã đo: model bịa chuỗi `[tool_call]` khi thấy tool dạng chữ mà request không có `tools` (27B 44/8.500, Flash Next 322, Qwen4 7/262); dùng `tools` thật thì 0 |
| Không dựa vào câu chữ để ép model chốt đáp án hay để model dám nói "chưa làm được". Việc đó do harness làm: trần bước, lượt cuối có lời nhắc và không chạy tool (mục 4), kiểm bằng code | Đã đo trên Qwen3.6-35B: bảo model thử lại khi nó chỉ kể lể thì thất bại (0.375 / 0.444); cổng bằng code đưa chốt sai từ 0.720 xuống 0.480 |
| Không viết câu mở kiểu "thiếu thì cứ gọi thêm tool". Nói rõ số bước có hạn | Đã đo trên 35B: với prompt cho phép như vậy, agent code không chịu chốt dù đã có đáp án (52% ở 8K, 75% ở 32K) |
| Khai ít tool; chỉ khai tool agent thật sự cần | Đã đo một nhiệm vụ trên 35B: thêm 6 tool tra cứu làm recall giảm 0.515 xuống 0.333. Chưa có ngưỡng số tool; 12 tool vẫn cho mọi lời gọi đúng schema |
| Không điều khiển thinking trong thân file. Thinking là tùy chọn của harness | Thinking mặc định bật ở cả 35B, Flash Next và Qwen4; bật lên với tool không lợi (0.766 so với 0.786) và tốn 856-1.519 token mỗi câu trả lời |
| Thân file không giả định mình là message đầu tiên | Đã đo: trên vLLM, renderer của Qwen4 chèn một lượt system "Reasoning effort is set to off." trước prompt |
| Kết quả cần máy đọc thì ghi rõ khuôn một dòng để code parse được | Đã đo trên 35B: parse "Answer: (none)" thành "không thấy" là một trong các cổng có tác dụng |
| Không tả định dạng lời gọi tool và không ghi dòng mức suy nghĩ trong thân file | Template của Qwen4 tự chèn cả hai vào lượt system đầu (`micro_harness`, đọc từ template) |
| Chỉ một message `system` cho mỗi request | Qwen3.6 trên vLLM từ chối khi có nhiều message system (báo cáo từ hai harness khác); Qwen4 chưa đo |
| Thân file ngắn. File của sub agent nói rõ nó làm việc cho ai và trả về cái gì | Tiền lệ: prompt agent con ở 7 hệ thống chỉ bằng 4-56% prompt agent cha, 19/22 nói rõ làm việc cho ai. `micro_harness` đề xuất prompt 71-166 token cho Qwen local, chưa đo |
| Cơ chế của tool (thời gian chờ, cắt output) viết trong mô tả tool, không viết trong thân file | Khuyến nghị của `micro_harness`, chưa đo |

Chưa có số liệu, nên chưa thành luật:

- **Độ dài system prompt.** Số gần nhất: 12 schema tool tốn 2.8K token và không làm giảm độ đúng ở context 8K. Harness ghi số
  token của system prompt vào log để sau này đo.
- **Tiếng Anh hay tiếng Việt.** Chỉ có một so sánh ngôn ngữ chỉ dẫn (một nhiệm vụ, 35B): chỉ dẫn tiếng Việt cho báo động giả
  0.050, tiếng Anh 0.220, recall bằng nhau. Qwen4 chưa có số. Chưa chọn.
- **Thứ tự các phần, Markdown hay thẻ XML, chữ in hoa, ví dụ few-shot, luật đặt ở system hay nhắc lại cuối message user.** KB
  không có thí nghiệm nào.
- **Cách viết `description` của agent và của tool.** KB không có số đo; chỉ có tiền lệ "dùng khi nào" ở trên.
- **Luật nhắc lại do harness chèn.** Một báo cáo đơn lẻ trên Qwen4 (còn tranh cãi): luật trong system prompt làm model dừng 1/100
  lần, cùng luật đặt trong message `user` cuối làm model dừng 52/60 lần. Nếu đúng thì lời nhắc quan trọng nên do harness chèn
  ở cuối, không nằm trong file agent. Cần tự đo trước khi dựa vào.

**Mâu thuẫn chưa giải: thinking bật hay tắt.** `v_shape` đo trên Qwen3.6-35B thấy bật thinking với tool không lợi và tốn token,
nên mặc định đề xuất là tắt. `micro_harness` lại lấy Qwen4 trên vLLM **bật thinking** làm cấu hình chuẩn, và ghi nhận Qwen4 cần mức
suy nghĩ được gửi tường minh và giữ cố định suốt lần chạy. Chưa có số đo nào về thinking với tool trên Qwen4. Vì vậy
thinking là một tùy chọn của harness (mục 7), để chạy được cả hai và tự đo.

Việc harness phải làm kèm, không thuộc file agent: lọc bằng code các chuỗi giống lời gọi tool viết bằng chữ trong câu trả lời.

## 4. Vòng agent

```mermaid
flowchart TD
    A["system prompt + nhiệm vụ"]:::data --> B["Gọi LLM, kèm danh sách tool"]:::model
    B --> C{"LLM trả gì?"}:::gate
    C -- "văn bản" --> Z[("Kết quả của agent")]:::data
    C -- "gọi tool MCP" --> D["Cổng MCP chạy tool"]:::code
    C -- "gọi call_agent" --> E["Chạy vòng này cho sub agent"]:::code
    D --> F["Thêm kết quả vào hội thoại"]:::code
    E --> F
    F --> G{"Chạm max_steps?"}:::gate
    G -- "chưa" --> B
    G -- "rồi" --> Y["Lượt cuối: thêm lời nhắc,<br/>không chạy tool nữa"]:::model
    Y --> Z

    classDef code fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef model fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef data fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef gate fill:#FAEEDA,stroke:#854F0B,color:#412402
```

- Danh sách tool gửi cho LLM gồm: các tool MCP agent được thấy, cộng `call_agent` nếu agent có sub agent.
- Lời gọi sai (tên tool lạ, thiếu tham số, JSON hỏng) không làm dừng vòng: harness trả một dòng lỗi làm kết quả tool, vẫn tính
  một bước.
- Trần `max_steps` là thứ duy nhất chặn vòng lặp vô hạn, nên có ngay từ bản đầu.
- **Lượt cuối** (đề xuất, sửa sau khi thử trên vLLM và oMLX): harness thêm một message `user` nói tool không còn dùng được và
  yêu cầu trả lời bằng chữ (nói điều đã biết, hoặc nói chưa làm xong), rồi gọi với **`tool_choice: auto` và nguyên danh sách
  tool**. Không dùng `none`, vì:
  - vLLM (cả hai frontend): chỉ đặt `none` thì model vẫn định gọi tool và response rỗng.
  - oMLX: `none` bỏ tool khỏi prompt, model nói nó chưa từng có tool, và prefix cache mất.
  - Ollama: `none` bị bỏ qua, model vẫn gọi tool.
  - Với message nhắc và `auto`, Qwen4 trên oMLX, Qwen4 trên vLLM và Gemma 26B trên Ollama đều trả lời bằng chữ đúng yêu cầu,
    prompt giữ nguyên phần đầu.
- Nếu ở lượt cuối model vẫn gọi tool, harness **không chạy** lời gọi đó. Lượt cuối rỗng hoặc chỉ có lời gọi tool thì agent kết
  thúc với kết quả "không có câu trả lời", ghi rõ trong log, không thử lại.
- Căn cứ của mục này là vài request đơn lẻ trên bốn endpoint, đủ để thấy cơ chế, chưa đủ để nói về tỉ lệ.

## 5. Sub agent

Sub agent được gọi như một tool, là tool duy nhất do lõi cung cấp:

| | |
|---|---|
| Tên | `call_agent` |
| Tham số | `agent` (một trong các tên ở `sub_agents`), `task` (văn bản) |
| Kết quả | câu trả lời cuối của sub agent, dạng văn bản |

- **Context riêng:** sub agent bắt đầu với system prompt của nó và `task`, không thấy hội thoại của agent cha. Cha cần gì thì
  phải viết vào `task`.
- **Chỉ trả kết quả cuối:** các bước trung gian của sub agent không quay về context của cha. Đây là lý do chính để có sub
  agent với model local: KB khuyên giữ context 8K-16K, và việc dài được chia thành nhiều context ngắn.
- **Tuần tự:** cha chờ sub agent xong rồi mới đi tiếp. Chưa chạy song song.
- **Trần độ sâu:** `max_depth` chung cho cả phiên (đề xuất 2: gốc, con). Agent không được gọi chính nó.
- **Cùng một model:** bản đầu mọi agent dùng chung một model. Trên Mac, đổi tên model trong request sẽ đẩy model đang nạp ra khỏi
  RAM.
- Mô tả của `call_agent` được dựng từ `name` và `description` của các sub agent mà agent đó được gọi.

## 6. MCP

- **Một cổng, dùng chung:** `he_thong` mở mỗi MCP server một lần và giữ kết nối. Mọi agent, kể cả sub agent, gọi qua cùng kết nối đó.
- **Trạng thái cũng chung:** vì dùng chung kết nối, cái gì một agent để lại trong một server thì agent khác thấy. Với server
  shell, đó là thư mục `/work`: cha và con chuyển file cho nhau qua đó thay vì nhét nội dung vào `task`.
- **Tên tool:** `<server>__<tool>`, để hai server không đụng tên.
- **Lọc theo agent (đã chốt 2026-12-12):** kết nối thì chung, nhưng mỗi agent chỉ được gửi schema của những tool trong `mcp_tools`. Lý do: KB ghi
  nhận thêm 6 tool tra cứu làm recall giảm từ 0.515 xuống 0.333 (một nhiệm vụ, Qwen3.6-35B), và schema tool tốn context.
- **Gọi tuần tự:** một lúc chỉ một lời gọi tới mỗi server, vì các agent chạy tuần tự.
- **Shell là một MCP server**, không phải tool của lõi. Thiết kế sandbox và hai tool `shell`, `python` ở
  `notes_shell_va_may.md` mục 4-5 dùng lại được nguyên, chỉ đổi chỗ đặt.

## 7. LLM

- Một endpoint OpenAI API có `tools`.
- Model nhắm tới (đã chốt 2026-12-12): **Qwen4 35B** hoặc **Qwen Flash Next**. Bản thử đầu tiên: `Qwen4-35B-A3B-oQ4e-mtp`
  trên oMLX ở máy Mac. Qwen4 35B cũng có trên senlab (`qwen4-35b-a3b`, vLLM, cổng 18300): cổng này dành riêng cho
  `v_shape` tới khi họ chạy xong (khoảng 2-4 ngày từ 2026-12-12), **không gửi request vào**. Flash Next trên senlab đang tắt.
  Model nhỏ để thử hình dạng response: `qwen3.5-2b` trên senlab cổng 18402, tải nhẹ.
- `tool_choice`: lõi chỉ dùng `auto`. `none` có nghĩa khác nhau giữa các phần mềm host (mục 7.1) nên không dùng cho lượt cuối.
- **Thinking là một tùy chọn của harness** (đã chốt 2026-12-12): `thinking` nhận `on` hoặc `off`, đặt một lần cho cả phiên,
  áp cho mọi agent, không đổi giữa chừng. Harness chỉ nói bật hay tắt; gói client dịch thành trường đúng của từng phần mềm host
  (mục 7.1). Mặc định đề xuất: `off`.
- Luôn gửi `max_tokens`. Khi bật thinking, token suy nghĩ cũng tính vào `max_tokens`.
- Khác biệt giữa các phần mềm host (vLLM, oMLX, Ollama, llama.cpp) nằm trong gói client, mục 7.1. Ghi chú theo từng máy ở
  `notes_shell_va_may.md` mục 7 là bản cũ.

### 7.1 Gói OpenAI client tự viết (đã chốt 2026-12-12, thiết kế trước các phần khác)

Không dùng SDK. Đây là một gói riêng, đứng độc lập: không biết gì về agent, MCP hay sub agent. Lõi harness chỉ thấy mặt ngoài
đã chuẩn hóa của nó. Lý do tách: các server local cùng nói "OpenAI API" nhưng lệch nhau ở nhiều chỗ nhỏ, và chỗ lệch đó phải
nằm gọn một nơi.

**Phần mềm host LLM phải chạy được**

Gói phân biệt theo **phần mềm host**, không theo máy: hai máy chạy cùng phần mềm thì gói đối xử như nhau, và một máy đổi phần
mềm thì chỉ đổi một dòng cấu hình.

Ước lượng từ ba máy đã hỏi (2026-12-12): **ba phần mềm host đang có, cộng llama.cpp chưa máy nào chạy. Gói nhắm bốn phương ngữ.**

| Phần mềm | Thấy ở đâu | Tình trạng khảo sát |
|---|---|---|
| vLLM | senlab (Docker). Hai biến thể: bản dev có frontend Rust cho Qwen4, và bản 0.32-0.33 frontend Python cho các model khác | đã gửi request thật tới cả hai biến thể |
| oMLX | Mac (0.8.5) | đọc source và đã gửi request thật |
| Ollama | wee (0.40.21, đang chạy), Mac (đang tắt) | đã gửi request thật tới wee |
| llama.cpp (`llama-server`) | chưa máy nào chạy | chỉ đọc tài liệu chính thức (README của server và trang function calling, nhánh master, 2026-12-12); chưa chạy thử |

Không tính: LiteLLM và Open WebUI trên Mac là proxy và giao diện, không host model. Gói gọi thẳng phần mềm host, không qua proxy
(các route LiteLLM trên Mac đang trỏ tới một model oMLX không có). Không thấy LM Studio hay phần mềm host nào khác trên ba máy.

**Khác biệt giữa các phần mềm**

| | vLLM | oMLX | Ollama | llama.cpp |
|---|---|---|---|---|
| Khóa | tùy cách khởi động (`--api-key`): có endpoint cần, có endpoint không | bắt buộc Bearer | không có (**đã thử**) | tùy `--api-key`; ví dụ trong tài liệu dùng Bearer; `/health` không cần khóa |
| Tắt thinking | `reasoning_effort: "none"`, hoặc `chat_template_kwargs.enable_thinking: false`; `"off"` bị 400 | `chat_template_kwargs.enable_thinking: false`, hoặc `reasoning_effort: "off"`; `"none"` cũng tắt được (**đã thử**). Gửi `enable_thinking: false` cùng `reasoning_effort: "high"` thì nhận 200 và thinking tắt (**đã thử**; source ghi có trường hợp mâu thuẫn bị 422) | `reasoning_effort: "none"` (**đã thử**). `"off"` không báo lỗi nhưng thinking **vẫn bật**. Không gửi `chat_template_kwargs`, `options`, `num_ctx` | `reasoning_effort: "none"`, hoặc `chat_template_kwargs.enable_thinking: false` |
| Bật thinking | `reasoning_effort` một trong `minimal` đến `max` theo schema; có báo cáo `medium` bị 400 với Qwen4, chưa kiểm | `reasoning_effort` một trong `low`, `high`, `xhigh` | `reasoning_effort: "high"` (**đã thử**); không gửi gì cũng là bật | `reasoning_effort` khác `none`: giá trị được đưa cho template của model |
| Phần suy nghĩ trả ở | `message.reasoning` trên cả hai frontend (**đã thử**). Riêng bản Python 0.32 với Qwen3.5: request không nói gì về thinking thì cả **câu trả lời** nằm trong `reasoning`, `content` là `null` | `message.reasoning_content` | `message.reasoning` (**đã thử**) | `message.reasoning_content`; tùy cờ `--reasoning-format`, có thể nằm nguyên trong `content` |
| Parser tool | cờ khởi động, theo model (`qwen4`, `qwen3_coder`) | cố định theo kiến trúc model (`qwen3_coder` cho Qwen4) | theo model; `gemma4` báo có khả năng `tools` và `thinking`, gọi tool chạy được (**đã thử**) | tự chọn theo template của model (`--jinja`); template lạ thì dùng dạng Generic, tốn token hơn |
| `tool_choice` tin được | `auto`, `none` (**đã thử** trên cả hai frontend). `none` giữ tool trong prompt rồi chặn lời gọi; model vẫn định gọi thì response **rỗng hoàn toàn** | `auto`, `none` (**đã thử**). `none` **bỏ hẳn tool khỏi prompt** (prompt 114 token so với 271): model nói nó không có tool nào, và prefix cache mất từ đầu | chỉ `auto`. **`none` bị bỏ qua**: model vẫn trả lời gọi tool (**đã thử**) | tài liệu không nêu cho `/v1/chat/completions` |
| Trường lạ trong request | trường lạ cấp ngoài cùng bị bỏ qua lặng lẽ trên cả hai frontend (**đã thử**); giá trị sai của trường có thật thì bị 400 | bị bỏ qua lặng lẽ | bị bỏ qua lặng lẽ (**đã thử**) | tài liệu không nêu |
| Trường rỗng trong response | chưa rõ | bị bỏ hẳn, không phải `null` | có tool call thì `content` là chuỗi rỗng `""`; không suy nghĩ thì `reasoning` vắng (**đã thử**) | tài liệu không nêu |
| `finish_reason` | đã thấy `stop`, `length`, `tool_calls` | `stop`, `length`, `tool_calls`, `abort`, `error`; có tool call mà bị cắt thì là `length` | đã thấy `stop`, `length`, `tool_calls` | tài liệu không liệt kê; một ví dụ ghi `"tool"` cho lượt gọi tool, với tên và tham số nằm thẳng trong `tool_calls[]` |
| Thân lỗi | `{"error":{"message","type","param","code"}}` trên cả hai frontend (**đã thử**); `code` là số, `type` không nhất quán (`Bad Request`, `BadRequestError`, `NotFoundError`) | `{"error":{"message","type","param","code"}}`, `code` thường là `null`, `param` có thể là số (**đã thử** 401, 404, 422); **có thể đến với mã 200** khi lỗi xảy ra muộn | `{"error":{"message","type","param","code"}}`, `code` là `null` (**đã thử** 404, 400) | `{"error":{"code","message","type"}}` |
| Mã lỗi riêng | chưa rõ | 409 model đang nạp hoặc bận; 503 hàng đợi đầy kèm `Retry-After`; 507 thiếu RAM | chưa rõ | 503 `unavailable_error` khi đang nạp model; 501 `not_supported_error` |
| Thân response chậm | chưa rõ | quá 2 giây: trả 200 ngay, thân bắt đầu bằng dấu cách, cứ 10 giây thêm một dấu cách (**đã thấy** một dấu cách ở request 2.8 giây) | chưa rõ | tài liệu không nêu |
| `usage` | `completion_tokens_details.reasoning_tokens`; `prompt_tokens_details` chỉ có khi bật cờ khởi động (endpoint Qwen4 không có trường này) (**đã thử**) | `prompt_tokens_details.cached_tokens`, `reasoning_tokens` (ước lượng), thêm `input_tokens`, `output_tokens` và các trường thời gian riêng | `prompt_tokens_details.cached_tokens`; không có `reasoning_tokens` (**đã thử**) | `prompt_tokens_details.cached_tokens`; thêm object `timings` (có `cache_n` là số token dùng lại) |
| Sampling khi không gửi | mặc định của model | mặc định của model; `temperature: 0` là greedy | chưa rõ | temperature 0.8, top_k 40, top_p 0.95, min_p 0.05; tài liệu không nói `temperature: 0` là greedy |
| Prefix cache | bật bằng cờ, tự dùng lại khi cùng phần đầu prompt | có dùng lại (**đã thử**: 34/39 và 205/271 token được báo là cached); source tả cache theo khối 2048 token, nhưng số đo cho thấy prompt ngắn hơn một khối vẫn được dùng lại | có dùng lại (**đã thử**): 87/138 token) | `cache_prompt` mặc định bật, theo slot; slot được chọn theo độ giống của prompt; tài liệu ghi có thể làm kết quả không tất định |
| Client ngắt kết nối | chưa rõ | server kiểm mỗi 2 giây rồi hủy request | chưa rõ | tài liệu không nêu; timeout đọc ghi của server mặc định 3600 giây |
| Đổi tên model trong request | lỗi (mỗi endpoint một model) | nạp model khác, đẩy model đang chạy ra khỏi RAM | nạp model khác; tên không có thì 404 (**đã thử**) | bản một model: tài liệu không nêu; chế độ router: nạp model theo trường `model` |

Nguồn: `senlab_admin`, `mac_admin`, KB `ctx_v_shape`. Ô "chưa rõ" là chưa ai kiểm. Cột llama.cpp lấy từ
[README của server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) và
[trang function calling](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md); "tài liệu không nêu"
nghĩa là phải dò trên bản chạy thật.

Riêng llama.cpp, tài liệu còn ghi:

- Tool calling cần template Jinja của model (`--jinja`); có thể phải chỉ định file template riêng.
- KV cache lượng tử hóa mạnh (ví dụ `q4_0`) làm tool calling kém đi rõ. Điều này đáng lưu ý cho wee, nơi Ollama đang chạy
  Gemma với KV `q4_0` (Ollama dựng trên llama.cpp).
- `parallel_tool_calls` mặc định tắt và chỉ có ở một số model.
- Mặc định sampling của llama.cpp không phải của model, nên càng phải luôn gửi `temperature`.

Rút ra:

- Không có một cách bật / tắt thinking nào đúng trên cả ba phần mềm; tên trường suy nghĩ và dạng lỗi cũng khác nhau.
- Mã 200 không có nghĩa là thành công (oMLX).
- Mọi trường trong response phải coi là có thể vắng.
- oMLX và vLLM 0.32 đều bỏ qua trường lạ: gõ sai tên một trường trong cấu hình sẽ không báo lỗi ở đâu cả. Gói phải tự kiểm tên
  trường trong `body` với danh sách trường đã biết của phương ngữ, và cảnh báo trường lạ.
- Request không nói gì về thinking là nguy hiểm (vLLM 0.32 trả câu trả lời vào `reasoning`). Gói **luôn** gửi một trong hai mảnh
  `thinking_on` / `thinking_off`, không bao giờ để mặc định của server.
- `tool_choice: none` có **ba nghĩa khác nhau** trên ba phần mềm đã thử: vLLM giữ tool trong prompt rồi chặn lời gọi (có thể
  cho response rỗng); oMLX bỏ hẳn tool khỏi prompt (model tưởng mình không có tool, và mất prefix cache); Ollama bỏ qua, model
  vẫn gọi tool. Lõi vì vậy chỉ dùng `auto` (mục 4). Gói vẫn phải báo được trạng thái "rỗng".
- `reasoning_effort: "none"` tắt được thinking trên cả vLLM (hai frontend), oMLX và Ollama (đã thử), và theo tài liệu thì cả
  llama.cpp. Đây là mảnh `thinking_off` mặc định cho mọi phương ngữ.
- `reasoning_effort: "off"` thì nguy hiểm: oMLX hiểu là tắt, vLLM trả 400, Ollama không báo lỗi mà vẫn để thinking bật. Gói
  không bao giờ gửi giá trị này.
- Lượt cuối kiểu "thêm lời nhắc, giữ `auto`" (mục 4) cho câu trả lời bằng chữ trên cả ba phần mềm đã thử.
- Tham số tool model sinh ra có thể lẫn ký tự thừa: Gemma trên Ollama trả `"wc -l /work/data.csv\n"`, có xuống dòng ở cuối.
  Gói giữ nguyên; tool tự xử lý.
- Phần còn lại (`messages`, `tools`, `tool_calls`, `usage` cơ bản) giống nhau.

**Cấu hình hai tầng: phương ngữ và endpoint**

Chỗ khác nhau chia làm hai loại, nên cấu hình cũng hai tầng.

*Phương ngữ* (`dialect`): mỗi phần mềm host một bản, đi kèm gói. Thêm phần mềm host mới là thêm một phương ngữ.

| Trường | Ý nghĩa |
|---|---|
| `name` | `vllm`, `omlx`, `ollama`, `llamacpp` |
| `thinking_off`, `thinking_on` | hai mảnh trường mặc định; gói gộp đúng một mảnh vào request theo tùy chọn `thinking` của harness |
| `forbidden` | các trường không bao giờ được gửi tới phần mềm này (ví dụ `options`, `num_ctx` với Ollama). Gói từ chối ngay khi cấu hình có chúng, vì có phần mềm sẽ bỏ qua lặng lẽ |
| `busy_status` | các mã HTTP nghĩa là "máy bận, thử lại được" |
| `auth` | cách gửi khóa |

*Endpoint*: mỗi địa chỉ đang phục vụ một model là một bản, do người dùng viết. Thêm máy mới, hay đổi model trên máy cũ, là
thêm hay sửa một endpoint; không sửa gói.

| Trường | Ý nghĩa |
|---|---|
| `dialect` | tên phương ngữ |
| `base_url` | ví dụ `http://<máy>:8000/v1` |
| `model` | tên model, cố định cho cả phiên |
| `api_key_env` | tên biến môi trường chứa khóa; trống nếu không cần. Khóa không nằm trong file cấu hình, không ghi vào log |
| `max_tokens` | luôn gửi |
| `temperature` | luôn gửi, vì mặc định khác nhau; 0 cho thí nghiệm |
| `timeout_s` | thời gian chờ tổng của một request. vLLM: nên từ 10 phút cho prompt dài. oMLX: header đến sau khoảng 2 giây, thân chỉ đến khi sinh xong, nên đây là thời gian chờ đọc thân |
| `max_concurrent` | số request cùng lúc tới endpoint này; tùy cách khởi động trên từng máy |
| `body` | các trường thêm, gộp vào cấp ngoài cùng của request |
| `thinking_off`, `thinking_on` | tùy chọn; ghi đè mảnh của phương ngữ |

Vì sao endpoint được ghi đè thinking: cách bật / tắt phụ thuộc cả phần mềm lẫn template của model. Trên cùng vLLM, Qwen4 nhận
`reasoning_effort`, còn các model Qwen3.x dùng `chat_template_kwargs`.

Phương ngữ chỉ ảnh hưởng tới **việc dựng request và việc phân loại lỗi để thử lại**. Việc chuẩn hóa response thì chung một bộ
cho mọi phần mềm và viết theo kiểu chịu được mọi biến thể đã thấy (đọc cả `reasoning` lẫn `reasoning_content`, trường vắng hay
`null`, lỗi trong thân 200). Lý do: hai biến thể vLLM đã lệch nhau ngay trong cùng một phần mềm, nên rẽ nhánh theo tên phần mềm
không đủ tin.

**Ba lớp của gói**

```mermaid
flowchart LR
    H["Lõi harness"]:::code -- "yêu cầu chuẩn hóa" --> B["Dựng request<br/>theo phương ngữ"]:::code
    B --> T["Gửi HTTP<br/>khóa, thời gian chờ, thử lại"]:::code
    T <--> S["Server"]:::model
    T --> N["Chuẩn hóa response<br/>và lỗi"]:::code
    N -- "kết quả chuẩn hóa" --> H
    P[("Phương ngữ<br/>+ endpoint")]:::data --> B
    P --> T
    P --> N

    classDef code fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef model fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef data fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```

**Mặt ngoài: yêu cầu chuẩn hóa** (thứ lõi đưa vào)

- Danh sách message, bốn vai: `system`, `user`, `assistant` (văn bản, có thể kèm các lời gọi tool), `tool` (kết quả, kèm id của
  lời gọi).
- Danh sách tool: tên, mô tả, schema tham số. Trống thì gói bỏ hẳn trường `tools`.
- Chế độ tool: `auto` hoặc `none`. Gói không nhận giá trị khác, vì không phần mềm host nào ở trên bảo đảm chúng.
- Thinking: `on` hoặc `off`, lấy từ tùy chọn của harness.

Lõi không đặt được trường tùy ý vào request; mọi trường riêng đi qua phương ngữ và endpoint.

**Mặt ngoài: kết quả chuẩn hóa** (thứ lõi nhận về)

| Trường | Chuẩn hóa từ đâu |
|---|---|
| `text` | `message.content`; vắng, `null` và chuỗi rỗng đều thành rỗng; khoảng trắng đầu cuối bị bỏ (đã thấy `"\n\n391"` khi bật thinking); khối `<think>...</think>` lẫn trong đó được tách sang `reasoning` |
| `reasoning` | `message.reasoning` hoặc `message.reasoning_content`, cái nào có thì lấy. Chỉ để ghi log. Ngoại lệ: thinking đang `off` mà `text` rỗng, không có lời gọi tool, và `reasoning` có chữ, thì chữ đó được chuyển sang `text` và đánh dấu `text_from_reasoning` |
| `empty` | đúng khi `text` rỗng và không có lời gọi tool nào. Lõi quyết định làm gì; gói không tự thử lại |
| `tool_calls[]` | mỗi cái có `id`, `name`, `arguments`. Đọc được cả dạng chuẩn (`function.name`, `function.arguments`) lẫn dạng tên và tham số nằm thẳng trong phần tử, như ví dụ trong tài liệu llama.cpp |
| `tool_calls[].arguments` | luôn là một object JSON. Server trả chuỗi JSON thì parse; trả object thì giữ. Parse hỏng thì giữ chuỗi gốc và đánh dấu lỗi, không ném lỗi: lõi quyết định trả gì cho model. Lưu ý: oMLX tự đổi tham số hỏng thành `{}`, nên gói không thấy được lỗi này; lõi phải kiểm tham số bắt buộc |
| `tool_calls[].id` | lấy của server; thiếu thì gói tự sinh, để message `tool` trả lời luôn có id |
| `finish` | `stop`, `tool_calls`, `length`, hoặc `other` kèm giá trị gốc (ví dụ `abort`, `error` của oMLX). `tool` (ví dụ trong tài liệu llama.cpp) được coi như `tool_calls`. Có lời gọi tool trong message thì coi là lượt gọi tool, bất kể `finish` ghi gì, trừ `length`. `length` thắng `tool_calls`: có lời gọi tool mà `finish` là `length` thì lời gọi có thể bị cụt |
| `usage` | `prompt`, `completion`; `reasoning`, `cached` có thì ghi, không có thì để trống. Trường thời gian riêng của server nằm trong `raw` |
| `raw` | nguyên thân response, để ghi log và soi khi chuẩn hóa sai |

**Lỗi chuẩn hóa**

| Loại | Khi nào | Gói làm gì |
|---|---|---|
| `auth` | 401, 403 | trả lỗi ngay |
| `bad_request` | 4xx khác | trả lỗi ngay, kèm thông điệp của server. Đây là lỗi của harness hoặc của cấu hình endpoint |
| `busy` | 409, 429, 503 | chờ theo `Retry-After` nếu có, thử lại vài lần có trần, rồi trả lỗi. Request chưa được chạy nên thử lại là an toàn |
| `no_memory` | 507, hoặc lỗi `prefill_memory_exceeded` | trả lỗi ngay: thử lại không giúp, phải giảm context hoặc giải phóng RAM |
| `server` | 5xx khác | thử lại một lần sau khi chờ, rồi trả lỗi |
| `network` | không kết nối được, đứt giữa chừng | như `server` |
| `timeout` | quá `timeout_s` | đóng kết nối, trả lỗi, **không** thử lại. oMLX hủy request khi client ngắt; các server khác chưa rõ, request có thể vẫn chạy |
| `late_error` | 200 nhưng thân có khóa `error` | phân loại theo `error.code` và `error.type` như các dòng trên |
| `malformed` | 200, không có `error`, nhưng thân không phải JSON hoặc thiếu `choices` | trả lỗi, kèm thân gốc |

Thông điệp lỗi của server đọc mềm theo thứ tự: `error.message`, rồi `message`, rồi nguyên thân dạng chữ. Thân response luôn được
bỏ khoảng trắng ở đầu trước khi parse, và luôn được kiểm khóa `error` trước khi đọc `choices`, kể cả khi mã là 200.

**Giữ được prefix cache**

Cả oMLX và vLLM dùng lại phần đầu prompt đã tính nếu nó không đổi. Với prefill khoảng 420 token/giây trên Mac, đây là khoản
tiết kiệm lớn nhất của mỗi bước. Gói và lõi phải giữ ba điều:

- System prompt và danh sách tool của một agent không đổi trong suốt một lần chạy, và luôn nằm đầu request.
- Hội thoại chỉ được nối thêm ở cuối. Sửa hay xóa một message cũ làm mất cache từ chỗ đó trở đi.
- Gói dựng request theo thứ tự trường và thứ tự tool cố định, để hai request giống nhau cho ra cùng chuỗi byte.

Hệ quả cho sau này: cắt lịch sử (mục 9) đụng trực tiếp vào điều thứ hai, nên phải cắt theo đợt lớn và hiếm, không cắt mỗi bước.
Gói ghi `usage.cached` vào log để thấy cache có được dùng hay không.

Ranh giới trách nhiệm: gói chỉ lo việc gửi, nhận và chuẩn hóa. Tên tool có tồn tại không, tham số có khớp schema không,
`finish: length` xử lý ra sao là việc của lõi (mục 4).

**Kiểm thử gói**

- Mỗi phần mềm host một bộ response mẫu lưu thành file (có tool call, không tool call, có suy nghĩ, lỗi 4xx). Gói chuẩn hóa các file
  này trong test, không cần server chạy.
- Mẫu phải lấy từ server thật. Đã có bộ đầu tiên: `samples/vllm-0.32-python/`, 17 cặp request và response lấy ngày 2026-12-12
  từ `qwen3.5-2b` trên senlab (vLLM 0.32, frontend Python). Gồm: thinking mặc định / tắt / bật, gọi tool, `tool_choice: none`,
  vòng có kết quả tool, bị cắt vì `max_tokens`, trường lạ, và bốn kiểu lỗi 4xx. Đây là model 2B dùng để xem hình dạng
  response, không phải để đo chất lượng.
- Bộ thứ hai: `samples/omlx-0.8.5/`, 18 bộ request, response và header lấy ngày 2026-12-12 từ `Qwen4-35B-A3B-oQ4e-mtp` trên
  Mac, cùng kịch bản với bộ vLLM. Khóa không nằm trong file nào.
- Bộ thứ ba: `samples/vllm-dev-rust/`, 14 bộ từ `qwen4-35b-a3b` trên senlab cổng 18300 (vLLM bản dev, frontend Rust).
- Bộ thứ tư: `samples/ollama-0.40.21/`, 13 bộ từ `gemma4:26b` trên wee. Địa chỉ gọi được từ máy này là cổng 11434 qua
  Tailscale; cổng 11435 ghi trong `nhan_vat/HARNESS.md` không trả lời.
- Chưa có mẫu cho llama.cpp: chưa máy nào chạy.
- Một danh sách dò khi thêm phần mềm host mới, hoặc khi phần mềm lên phiên bản: gọi không tool, gọi có một tool, tắt thinking, gửi sai tên model, gửi sai khóa. Kết quả dò
  ghi vào phương ngữ của phần mềm đó.

**Không làm trong bản đầu**

- Streaming. Hệ quả: chưa phát hiện được kết nối treo ngoài thời gian chờ tổng.
- Các endpoint khác (`/v1/responses`, `/v1/messages`), ảnh, `parallel_tool_calls`, `tool_choice` ép một hàm, ép JSON theo schema.
- Tự đếm token phía client.

**Còn chờ**

- Các ô "chưa rõ" của vLLM và Ollama trong bảng trên: hỏi `senlab_admin`, `wee_admin`, hoặc dò khi được phép gửi request.
- Thứ tự làm phương ngữ: `omlx` trước (model thử đầu tiên chạy ở đó), rồi `vllm`, rồi `ollama`. `llamacpp` viết theo tài liệu, nhưng chỉ coi là xong khi đã dò trên một bản chạy thật.
- Thư viện HTTP và JSON của Rust dùng cho gói: chưa chọn, chưa khảo sát.

## 8. Log

Mỗi dòng có `run`, `agent`, `depth`, `step`. Loại dòng: `agent_start` (nhiệm vụ, agent cha), `llm_call` (token, thời gian),
`tool_call` (tool, tham số, kết quả rút gọn, thời gian), `agent_end` (kết quả, lý do dừng). Từ log dựng lại được cây gọi giữa
các agent.

## 9. Chưa có trong bản tối giản

Để lõi nhỏ, những thứ sau chưa làm; ghi chú thiết kế đã có ở `notes_shell_va_may.md`:

- Cắt lịch sử khi context dài. Tạm thời dựa vào `max_steps` thấp và việc chia nhỏ qua sub agent.
- Kiểm kết quả bằng lệnh kiểm hoặc request "CÓ/KHÔNG".
- Sub agent chạy song song, sub agent dùng model khác.
- Cổng duyệt từng lời gọi tool, OAuth cho MCP server từ xa.
- Bộ nhớ giữa các phiên.

## 10. Quyết định còn chờ

1. **Ngôn ngữ viết lõi: đã chốt 2026-12-12, Rust.** Thay cho Go mà `nhan_vat/coding_path.md` tạm chọn. Việc kéo theo, chưa làm:
   - Máy Windows này chưa có bộ công cụ Rust (`cargo`, `rustc`, `rustup` không có trên PATH, không có `~/.cargo/bin`).
   - MCP client: `rmcp`, SDK chính thức của dự án MCP cho Rust. Chưa xem phiên bản, giấy phép, và phần client stdio.
   - Gọi LLM (đã tra 2026-12-12): OpenAI **không có SDK Rust chính thức**. Trang
     [thư viện của OpenAI](https://developers.openai.com/api/docs/libraries) liệt SDK chính thức cho TypeScript, Python, .NET,
     Java, Go, Ruby; Rust chỉ có ở mục thư viện cộng đồng với [`async-openai`](https://github.com/64bit/async-openai), kèm lời
     ghi OpenAI không kiểm tính đúng đắn hay an toàn của các thư viện này. Yêu cầu làm SDK Rust chính thức
     ([openai-go#628](https://github.com/openai/openai-go/issues/628)) đã đóng ở trạng thái "not planned" ngày 2026-12-09, với
     một bình luận nói sẽ xem xét vào năm 2027.
   - Đã chốt 2026-12-12: tự gọi HTTP, không dùng `async-openai`. Thiết kế ở mục 7.1.
2. **Dạng cấu hình agent: đã chốt 2026-12-12, mỗi agent một file Markdown.** Quy ước file ở mục 3.1, viết theo trả lời của `v_shape` và `micro_harness`.
3. **Thinking: đã chốt 2026-12-12, là tùy chọn `on` / `off` của harness.** Còn mở: giá trị mặc định (đề xuất `off`).
4. **Ngôn ngữ của system prompt:** tiếng Anh hay tiếng Việt. Chưa có số liệu đủ để chọn.
5. **Kiểu kết nối MCP bản đầu:** chỉ stdio (server chạy cạnh `he_thong`), hay cả HTTP. Đề xuất: stdio trước.
6. **MCP server shell chạy ở máy nào** và có lệnh chạy nền hay không (còn mở từ bản trước).
7. **Công nghệ frontend của Web UI** (mục 11). Đề xuất: SPA Svelte, build ra file tĩnh nhúng vào file chạy của `he_thong`.

## 11. Web UI: nơi quản lý hệ sinh thái agent

Phạm vi (đã chốt 2026-12-12): Web UI là một phần của `he_thong`, không phải trình xem log. Nó là nơi tạo agent, thêm MCP, khai
endpoint, chạy và theo dõi. Công nghệ ở dưới là **đề xuất, chưa chốt**.

**Việc UI phải làm được**

| Khu | Việc |
|---|---|
| Agent | danh sách, tạo, sửa, xóa; soạn system prompt; chọn tool MCP và sub agent từ danh sách đang có; hiện lỗi kiểm khi nạp (mục 3.1) ngay trên form |
| MCP | thêm, sửa, gỡ server; xem trạng thái kết nối; xem tool của từng server kèm mô tả và số token của schema |
| Endpoint | khai endpoint LLM (mục 7.1), chọn phương ngữ, chạy bộ dò và xem kết quả |
| Chạy | giao nhiệm vụ cho một agent, chọn endpoint và tùy chọn `thinking`, dừng giữa chừng |
| Theo dõi | cây agent gọi sub agent, từng bước, lời gọi tool và kết quả, token và cache; xem lại phiên cũ |

**Nguyên tắc**

- **File vẫn là nguồn sự thật.** Agent là file Markdown, MCP và endpoint là file cấu hình. UI đọc và ghi các file đó qua API của
  `he_thong`, không có cơ sở dữ liệu riêng. Nhờ vậy cấu hình vào được git, và agent chạy được khi không mở UI.
- **Một API cho mọi mặt ngoài.** `he_thong` là một tiến trình chạy lâu, mở API HTTP (JSON, cộng SSE cho sự kiện của phiên đang
  chạy). Web UI là một client của API đó; dòng lệnh cũng vậy. UI không có đường tắt nào vào bên trong, và không nói chuyện trực tiếp với harness.
- **Một lược đồ sự kiện.** Sự kiện đẩy qua SSE chính là dòng JSONL của log (mục 8), nên xem phiên đang chạy và xem lại phiên
  cũ dùng chung phần hiển thị.
- **Kiểm ở một chỗ.** Form trong UI không tự kiểm; nó gửi lên và hiện lại đúng các lỗi của bước kiểm khi nạp.
- **Bí mật không đi qua UI.** Khóa API và biến môi trường của MCP server nằm trong `.env`; UI chỉ chọn tên biến.
- **Chỉ nghe trên localhost** trong bản đầu. Thêm một MCP server kiểu stdio nghĩa là cho `he_thong` chạy một lệnh tùy ý trên máy,
  nên UI này tương đương quyền chạy lệnh. Mở ra mạng thì phải có đăng nhập trước.

**Việc này rơi vào đâu**

Harness không đổi: nó vẫn là vòng lặp của một lần chạy như mục 4. Mọi thứ UI cần thêm đều thuộc `he_thong`:

- Sổ agent và cổng MCP nạp lại được khi file đổi, không phải khởi động lại `he_thong`.
- Vòng đời kết nối MCP: thêm, gỡ, kết nối lại, báo trạng thái.
- Quản lý phiên chạy: danh sách phiên, dừng một phiên. Bản đầu chạy từng phiên một.

**Công nghệ đề xuất**

| Phần | Đề xuất | Lý do |
|---|---|---|
| Backend | server HTTP trong chính tiến trình `he_thong` (Rust) | một tiến trình, một file chạy |
| Frontend | SPA Svelte, build bằng Vite ra file tĩnh, nhúng vào file chạy | UI này có nhiều form liên kết nhau, trình soạn prompt, và một cây sự kiện cập nhật trực tiếp; viết bằng JavaScript thuần sẽ thành tự dựng một framework nhỏ |
| Trực tiếp | SSE | chỉ cần một chiều từ `he_thong` ra trình duyệt; lệnh từ trình duyệt đi bằng request thường |

Cái giá: cần Node lúc build frontend (không cần lúc chạy). Chưa khảo sát phiên bản và giấy phép của thư viện nào ở bảng trên.

Phương án khác:

- HTML dựng phía server cộng htmx: không cần Node, hợp với form; nhưng cây agent cập nhật trực tiếp và trình soạn prompt sẽ
  gượng.
- React thay Svelte: hệ thư viện lớn hơn, nặng hơn và nhiều khuôn mẫu hơn cho một UI cỡ này.
- Rust biên dịch sang WASM (Leptos, Dioxus): toàn bộ bằng Rust, nhưng build chậm và sửa giao diện chậm.

**Thứ tự làm đề xuất:** Theo dõi (chỉ đọc) trước, vì nó cần cho mọi thử nghiệm; rồi Chạy; rồi Agent và MCP; Endpoint sau cùng.


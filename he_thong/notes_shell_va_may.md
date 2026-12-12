# he_thong: ghi chú về tool shell, ngân sách context và hồ sơ máy

Đây là bản thiết kế đầu (2026-12-12), viết trước khi thu gọn về lõi tối giản ở `DESIGN.md`. Giữ lại làm tài liệu tham khảo cho
MCP server shell, cách cắt context, hồ sơ từng máy và các thử nghiệm sơ bộ. Chỗ nào lệch với `DESIGN.md` thì `DESIGN.md` đúng.
Mọi mục ghi "đề xuất" là chưa đo.

## 1. Mục tiêu và phạm vi

- Harness cho model host local, cỡ từ 20B đến dưới 200B tham số, trong đó **model tự gọi tool**.
- Tool cơ bản đầu tiên: truy cập shell để chạy lệnh và chạy Python, trong một môi trường riêng tách khỏi máy chủ.
- Khác với `nhan_vat/HARNESS.md`: ở đó code điều phối hết, model chỉ trả lời từng lời gọi. Ở đây model chọn bước kế tiếp, code
  giữ trần, kiểm tra và cắt context.
- Lõi harness không biết gì về `nhan_vat` hay Kling. Khả năng mới thêm bằng tool hoặc MCP (theo `nhan_vat/coding_path.md`).

Ngoài phạm vi bản đầu: MCP client, nhiều agent, giao diện, lệnh chạy nền, bộ nhớ dài hạn giữa các phiên.

## 2. Số liệu làm nền

Nguồn: knowledge base `ctx_v_shape` (repo `code-nha/tomo`, bản cập nhật 2026-12-11 chưa commit, chỉ có trên máy Mac). Số liệu
về tool đều từ **một model (Qwen3.6-35B-A3B NVFP4 trên vLLM), một seed, tool hỏi đáp và tool đọc code giả lập**. Chưa có số
liệu nào về shell hay Python thật.

| Ghi nhận | Hệ quả cho thiết kế |
|---|---|
| Bài code tụt điểm theo độ dài context ở mọi model; KB khuyên giữ 8K-16K | Trần context là ràng buộc chính, mục 6 |
| Schema của bộ tool trong KB tốn khoảng 2.8K token | Ít tool, mô tả ngắn; đo lại chi phí schema của hai tool ở đây |
| Thêm 6 tool tra cứu làm recall giảm 0.515 xuống 0.333 (một nhiệm vụ) | Bản đầu tối đa hai tool |
| Tool đưa vào dạng chữ: model bịa chuỗi `[tool_call]/[tool_result]` (gặp ở 35B, 27B, Flash-Next). Qua tools API có cấu trúc trên 35B: 0 lần, mọi lời gọi đúng schema | Dùng tools API của server; dạng chữ chỉ là đường lui |
| Một bước tool: accuracy EN 0.455 (8K) / 0.242 (32K), tỉ lệ chốt đáp án 0.477 / 0.250 | Phải có vòng nhiều bước và lượt chốt |
| Tối đa 3 bước tool rồi ép trả lời: EN 0.341 lên 0.911; nhưng khẳng định sai trên câu không có đáp án tăng 0 lên 0.735 | Lượt chốt phải cho phép "chưa làm được", và kết quả phải kiểm bằng code |
| Retry ở lượt bị ép trả lời chỉ thành công 14/52 và 8/35; request kiểm ngắn "CÓ/KHÔNG": 0 lỗi parse trên 653, chặn nhầm 2.1% | Dùng request kiểm ngắn, không dựa vào retry |
| Thinking bật với tool: 0.766 so với 0.786 khi tắt, output dài hơn khoảng 30 lần | Tắt thinking |
| Greedy không tái lập tuyệt đối khi server batching: kết quả khớp 88-92% | Thí nghiệm chạy nhiều lần, so tỉ lệ |
| Request dài có thể chờ tới khoảng 1.500 s; có một kết nối treo tới 3.600 s | Thời gian chờ theo độ im lặng |
| Cắt lịch sử chưa được xây và chưa đo | Phần mới phải tự thiết kế và đo, mục 6 |

## 3. Kiến trúc

```mermaid
flowchart LR
    U["Nhiệm vụ<br/>(văn bản + lệnh kiểm nếu có)"]:::data --> H
    subgraph H["Harness"]
        L["Vòng gọi tool<br/>trần bước, lượt chốt"]:::code
        C["Dựng context<br/>cắt lịch sử"]:::code
        V["Kiểm lời gọi<br/>kiểm kết quả"]:::code
    end
    H <--> M["Model server<br/>OpenAI API, tools"]:::model
    H --> S["Sandbox<br/>container Linux"]:::code
    S --> W[("/work")]:::data
    H -.-> G[("Log JSONL")]:::data

    classDef code fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef model fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef data fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```

- **Harness** là một tiến trình, nói chuyện với model qua OpenAI API (`/v1/chat/completions` có `tools`). Ngôn ngữ viết: Go theo
  `coding_path.md`, vẫn ở trạng thái tạm chọn.
- **Model server** nằm ngoài harness (vLLM trên senlab, Ollama trên wee). Harness chỉ biết địa chỉ, tên model và một hồ sơ tham
  số theo máy (mục 7).
- **Sandbox** là nơi duy nhất lệnh của model chạy. Harness không bao giờ chạy lệnh của model trên máy chủ.

## 4. Sandbox

Đề xuất: container Linux, sống suốt một phiên, hủy khi phiên kết thúc.

- **Vì sao Linux:** model quen bash hơn PowerShell; ranh giới container rõ hơn một shell Windows bị giới hạn.
- **Hệ file:** chỉ mount một thư mục làm việc vào `/work`. Không mount thư mục nhà, repo khác, hay socket của Docker.
- **Bí mật:** không có biến môi trường chứa khóa, không có token. Harness gọi model từ bên ngoài container.
- **Mạng:** tắt mặc định. Thư viện Python cần dùng thì cài sẵn trong image. Mở mạng là một cờ theo phiên, có danh sách cho phép.
- **Giới hạn:** CPU, RAM, số tiến trình, dung lượng `/work`, và thời gian mỗi lệnh.
- **Người dùng trong container:** không phải root.
- **Quyền:** ranh giới sandbox thay cho cổng duyệt từng lệnh. Trong sandbox model chạy gì cũng được; thứ gì ra khỏi sandbox
  (file kết quả chép về máy chủ, mở mạng) thì do người quyết.

Trạng thái giữa các lời gọi nằm ở **file trong `/work`**, không nằm ở tiến trình: mỗi lời gọi là một tiến trình mới, cwd luôn là
`/work`. `cd`, biến môi trường và biến Python không sống qua lượt. Đổi lại, lệnh treo không làm kẹt phiên, và mỗi bước chạy lại
được từ log.

## 5. Tool

Hai tool, mỗi tool một tham số bắt buộc.

| | `shell` | `python` |
|---|---|---|
| Tham số | `command` (chuỗi), `timeout_s` (tùy chọn) | `code` (chuỗi), `timeout_s` (tùy chọn) |
| Harness làm | chạy `bash -c` trong container, cwd `/work` | ghi `code` ra file trong `/work/.runs/`, chạy `python` trên file đó |
| Lý do tồn tại | mọi việc dòng lệnh | tránh heredoc và escape nhiều lớp khi code nhiều dòng |

Kết quả trả về model, cùng khuôn cho cả hai:

```
exit: <mã thoát | timeout | killed>
time: <giây>
stdout (<n> dòng, cắt còn đầu <a> + đuôi <b>):
...
stderr (<n> dòng, ...):
...
full: /work/.runs/<bước>.out
```

- Cắt theo ngân sách token của mục 6: giữ đầu và đuôi, ghi rõ đã bỏ bao nhiêu dòng. Bản đầy đủ luôn nằm ở file `full`, model tự
  `grep` hay `tail` khi cần.
- Hết giờ: giết cả nhóm tiến trình, trả `exit: timeout` kèm phần output đã có.
- Output nhị phân hoặc dòng quá dài: thay bằng một dòng mô tả (kích thước, loại), không đưa nguyên vào context.
- Mô tả tool nói thẳng ba điều: cwd luôn là `/work`; trạng thái không sống qua lượt; không có mạng.

**Kiểm lời gọi** (code, trước khi chạy): tên tool có thật, JSON hợp lệ, có đủ tham số bắt buộc, chuỗi không rỗng. Sai thì trả
một thông báo lỗi ngắn làm kết quả tool, tính vào trần bước. Câu trả lời có chứa chuỗi giống lời gọi tool viết bằng chữ thì coi là
lỗi khuôn, không chạy.

Chưa quyết: có gộp còn một tool `shell` hay không. Thí nghiệm T2 ở mục 9 trả lời.

## 6. Vòng gọi tool và ngân sách context

```mermaid
flowchart TD
    A["Dựng context"]:::code --> B["Gọi model, tools bật"]:::model
    B --> C{"Có lời gọi tool?"}:::gate
    C -- "có, hợp lệ" --> D["Chạy trong sandbox"]:::code
    C -- "có, sai khuôn" --> E["Trả lỗi ngắn"]:::code
    D --> F{"Chạm trần bước<br/>hoặc trần token?"}:::gate
    E --> F
    F -- "chưa" --> A
    F -- "rồi" --> G["Lượt chốt, tools tắt"]:::model
    C -- "không, model tự trả lời" --> H
    G --> H{"Có lệnh kiểm?"}:::gate
    H -- "có" --> I["Chạy lệnh kiểm trong sandbox"]:::code
    H -- "không" --> J["Request kiểm ngắn CÓ/KHÔNG"]:::model
    I --> K[("Kết quả: xong / chưa xong + bằng chứng")]:::data
    J --> K

    classDef code fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef model fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef data fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef gate fill:#FAEEDA,stroke:#854F0B,color:#412402
```

**Trần và lượt chốt**

- Trần bước là một tham số (`MAX_STEPS`). KB chỉ đo trần 3 cho bài hỏi đáp; việc shell nhiều khả năng cần nhiều hơn. Đề xuất
  bắt đầu ở 12 và đo ở 3, 6, 12, 24.
- Chạm trần thì gọi một lượt chốt với `tool_choice: none`. Lời nhắc lượt chốt cho hai lối ra ngang nhau: "đã xong, kết quả là..."
  hoặc "chưa làm được, vì...". Mục đích là giảm khẳng định sai mà KB đã thấy khi ép trả lời.
- Không retry lượt chốt.

**Kiểm kết quả**

- Nhiệm vụ có thể kèm một lệnh kiểm (ví dụ chạy test, so file). Harness chạy lệnh đó trong sandbox sau lượt chốt; mã thoát quyết
  định "xong", không phải lời model.
- Không có lệnh kiểm thì dùng một request riêng, ngắn, hỏi model "CÓ/KHÔNG" trên bằng chứng (lệnh cuối, mã thoát, đoạn output).
  Kết quả ghi là "model tự xác nhận", phân biệt với "code xác nhận".

**Ngân sách context** (đề xuất, trần 16K, chỉnh theo máy)

| Phần | Token | Ghi chú |
|---|---|---|
| System + schema hai tool | đo sau | mục tiêu dưới 1.5K |
| Nhiệm vụ | tới 2K | dài hơn thì ghi ra file trong `/work`, context chỉ giữ tóm tắt và đường dẫn |
| Sổ bước cũ | tới 2K | mỗi bước một dòng, do code viết |
| Các bước gần nhất, nguyên văn | tới 8K | lời gọi + kết quả đã cắt |
| Dự trữ cho câu trả lời | 2K | |

- Kết quả mỗi lệnh cắt ở khoảng 1K token (tham số `OUT_TOKENS`, đo ở 0.5K, 1K, 2K).
- Đếm token bằng số server trả về (`usage.prompt_tokens`), không tin bộ ước lượng phía client: KB ghi nhận ước lượng thiếu
  1.077-1.11 lần trên Qwen3.8.

**Cắt lịch sử** (phần chưa ai đo)

- Giữ nguyên văn `K` bước gần nhất, miễn là còn trong ngân sách.
- Bước cũ hơn rút thành một dòng do **code** viết, không dùng model tóm tắt: số bước, tool, 100 ký tự đầu của lệnh, mã thoát,
  đường dẫn file `full`.
- Nhiệm vụ gốc luôn nằm ở đầu, không bao giờ bị cắt.
- Model muốn nhớ điều gì lâu thì tự ghi vào file trong `/work` (ví dụ `notes.md`); mô tả tool nói rõ điều này. Harness không
  có tool ghi nhớ riêng trong bản đầu.
- Lý do chọn cách tất định: rẻ, tái lập được, và không thêm một lời gọi model có thể sai. Tóm tắt bằng model là phương án so
  sánh ở thí nghiệm T4.

## 7. Lời gọi model theo máy

Harness giữ một hồ sơ cho mỗi máy; luật của máy nằm ở hồ sơ, không rải trong code.

| | senlab (vLLM) | wee (Ollama) | Mac (oMLX 0.8.5) |
|---|---|---|---|
| Model | Qwen3.6-35B-A3B NVFP4 (đang tắt) | `gemma4:26b`, `31b` | `Qwen4-35B-A3B-oQ4e-mtp` (chưa nạp, request đầu tự nạp khoảng 11 s) |
| Tool | `tools` + parser `qwen3_coder`, đã đo | chưa đo tool calling | `tools` + parser `qwen3_coder` cố định; chưa ai thử gọi tool |
| `tool_choice` | `auto`, `none` | chưa rõ | chỉ tin `auto` và `none`; `required` và chỉ định hàm không được ép |
| Tắt thinking | `chat_template_kwargs.enable_thinking: false` ở mọi request | `reasoning_effort: "none"` | `chat_template_kwargs.enable_thinking: false`; mặc định bật mức high |
| Không được gửi | | `options`, `num_ctx`, `chat_template_kwargs` (có thể làm Ollama nạp lại model) | hai kiểu điều khiển thinking cùng lúc (template báo lỗi); tên model khác (đẩy Qwen4 ra khỏi RAM) |
| Context | 262144 | slot 131,072 hoặc 16,384 tùy run | không có trần cấu hình; RAM giới hạn, giữ mỗi request dưới khoảng 32K (ước đoán của admin) |
| Song song | host dùng chung, decode chậm khi có prefill của request khác | tuần tự; số slot hiện tại chưa rõ, hỏi `wee_admin` | tối đa 2 request, còn lại xếp hàng |
| Tốc độ đã đo | TTFT nguội p50 0.60 s (4K), 6.47 s (32K) | Gemma 31B decode 43.3 tok/s ở 4K | prefill khoảng 420 tok/s, decode khoảng 60 tok/s (14 request, prompt 5-6K) |
| Truy cập | qua `senlab_admin` | qua `wee_admin`, không có API key | bắt buộc API key (Bearer), xin từ chủ máy; chưa thử gọi từ máy Windows |

Riêng với Mac:

- Luôn gửi `max_tokens`: mặc định của server là 32.768, và token suy nghĩ cũng tính vào đó.
- Model chiếm khoảng 21.3 GB RAM và không tự gỡ khi rảnh. Máy dùng chung với Docker, Ollama và một pipeline phụ đề; báo trước khi
  chạy lô dài, chạy xong thì gỡ model nếu chủ máy đồng ý.
- Prefill 420 tok/s nghĩa là một context 16K mất khoảng 38 s nếu server không dùng lại cache của phần đầu prompt. Chưa biết oMLX
  có dùng lại hay không; cách cắt lịch sử ở mục 6 giữ phần đầu context ổn định là để tận dụng được nếu có.
- Qwen4 là model khác với Qwen3.6 mà KB đã đo; số liệu ở mục 2 không tự chuyển sang.

Chung cho mọi máy:

- Sampling: greedy cho thí nghiệm.
- Thời gian chờ: hai mức, tổng thời gian và **độ im lặng** (không nhận byte nào). Cần streaming hoặc keepalive để đo độ im lặng;
  KB chưa quyết việc này.
- Trạng thái máy (admin báo, chưa kiểm): endpoint 35B có tool trên senlab đã tắt; Flash-Next và Qwen3.8-27B không còn được
  serve; wee còn `gemma4:26b` và `31b`. Thao tác trên hai máy phải qua `senlab_admin` / `wee_admin` và cần chủ máy cho phép.

## 8. Log

Theo lệ của `nhan_vat`: JSONL chỉ ghi thêm, một dòng một sự kiện.

- `run_start`: nhiệm vụ, model, máy, hồ sơ tham số, image sandbox, các trần.
- `model_call`: số bước, `prompt_tokens`, `completion_tokens`, thời gian, có lời gọi tool hay không, lỗi khuôn nếu có.
- `tool_call`: tool, tham số nguyên văn, mã thoát, thời gian, số dòng trước và sau khi cắt, đường dẫn file `full`.
- `trim`: bước nào vừa bị rút thành một dòng.
- `final`: câu chốt, cách kiểm (code / model / không), kết quả kiểm.

Context gửi đi ở mỗi bước dựng lại được từ log. Viewer hiện có đọc JSONL nên dùng tiếp được sau khi thêm loại dòng mới.

## 9. Thử nghiệm sơ bộ

Làm trước khi viết harness đầy đủ; mỗi bài chỉ cần một script nhỏ và sandbox.

| | Câu hỏi | Cách đo |
|---|---|---|
| T1 | Model gọi `shell` / `python` đúng khuôn bao nhiêu phần trăm, hỏng kiểu gì | Khoảng 20 bài nhỏ có lệnh kiểm (đếm, sửa một lỗi, xử lý CSV), mỗi bài chạy 3 lần |
| T2 | Hai tool có hơn một tool không | Cùng bộ bài, chỉ `shell` so với `shell` + `python`; đếm lỗi escape và tỉ lệ xong |
| T3 | Trần bước và độ dài output nên là bao nhiêu | `MAX_STEPS` 3 / 6 / 12 / 24, `OUT_TOKENS` 0.5K / 1K / 2K |
| T4 | Cắt lịch sử tất định có đủ không | Bài dài trên 20 bước; so không cắt, cắt tất định, tóm tắt bằng model |
| T5 | Lượt chốt có nói sai không | Bài không làm được (thiếu file, yêu cầu mâu thuẫn); đếm lần nói "đã xong" |

Chỉ số chung: tỉ lệ xong theo lệnh kiểm, số bước, token mỗi bài, thời gian, số lời gọi sai khuôn.

## 10. Quyết định còn chờ

1. **Model thử đầu tiên: đã chốt 2026-12-12, Qwen4-35B trên Mac.** Còn chờ: API key của oMLX và thử gọi từ máy Windows. Các
   ứng viên đã xét:
   - Qwen4-35B trên Mac: server đang chạy, có tools API cùng parser với model đã đo; cần API key và khoảng 22 GB RAM trên máy
     dùng chung; chưa ai thử gọi tool.
   - Qwen3.6-35B trên senlab: có số liệu nền; endpoint đang tắt, phải nhờ bật lại.
   - Gemma trên wee: đang chạy; chưa có số liệu tool.

   Thứ tự sau đó (đề xuất): Gemma trên wee, rồi senlab khi cần so với số liệu nền.
2. **Sandbox chạy ở máy nào:** cùng máy với harness (Windows, qua Docker Desktop hoặc WSL2), hay một máy Linux. Đề xuất: cùng máy
   với harness.
3. **Lệnh chạy lâu và chạy nền** (server, training): đề xuất không có trong bản đầu, chỉ lệnh có thời gian chờ.
4. **Ngôn ngữ harness:** Go theo `coding_path.md`, hay Python cho giai đoạn thí nghiệm rồi viết lại. Đề xuất: script thí nghiệm
   T1-T5 bằng Python, harness chính bằng Go sau khi có số.
5. **Bộ bài cho T1:** tự viết hay lấy từ một bộ có sẵn.

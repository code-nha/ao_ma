# ao_ma, nhánh he_thong

Nhánh này xây `he_thong`: hệ sinh thái agent cho model host local cỡ 20B đến dưới 200B. Thiết kế đầy đủ ở
`he_thong/DESIGN.md`; đọc file đó trước khi đề xuất hay sửa gì.

## Cách làm việc

- Đang ở giai đoạn thiết kế và thử nghiệm sơ bộ. **Không viết code khi chưa được yêu cầu.** Sửa tài liệu thiết kế thì được.
- Quyết định đã chốt ghi ở mục 10 của `DESIGN.md`; không bàn lại nếu người dùng không mở lại.
- Trả lời bằng tiếng Việt.

## Khái niệm: ba từ, ba thứ

- **Harness** là vòng lặp điều khiển một LLM: dựng context, gọi LLM, chạy lời gọi tool, giữ các trần.
- **Agent = harness + LLM**, chạy với một system prompt và một danh sách tool.
- **`he_thong` không phải agent và không phải harness.** Nó chứa các agent, nên chứa cả harness, cùng mọi thứ dùng chung: sổ
  agent, cổng MCP, gói OpenAI client, endpoint LLM, log, API và Web UI.

Đừng dùng "harness" để chỉ cả hệ thống.

## Luật của agent

- Agent gọi được sub agent, qua tool `call_agent(agent, task)`. Sub agent có context riêng, chỉ trả về câu trả lời cuối.
- Mỗi agent là một file Markdown: frontmatter YAML, thân file là system prompt dùng nguyên văn.
- Agent gọi được MCP. Kết nối MCP dùng chung cho mọi agent; mỗi agent chỉ thấy tool được khai trong file của nó.
- Mọi khả năng (shell, Python, ...) đi vào qua MCP, không nằm trong harness.
- Thinking là một tùy chọn `on` / `off` của harness, đặt một lần cho cả phiên.

## Quyết định kỹ thuật đã chốt

- Viết bằng Rust.
- Gọi LLM bằng gói OpenAI client tự viết trên HTTP, không dùng SDK. Gói phân theo **phần mềm host** (vLLM, oMLX, Ollama,
  llama.cpp), không theo máy.
- Model nhắm tới: Qwen4 35B hoặc Qwen Flash Next.
- Web UI thuộc `he_thong`: nơi tạo agent, thêm MCP, khai endpoint, chạy và theo dõi.
- Harness chỉ dùng `tool_choice: auto`; `none` có nghĩa khác nhau trên từng phần mềm host.

## Máy và endpoint

- Các máy do session khác quản: `senlab_admin`, `mac_admin`, `wee_admin`. Kiến thức về model local: `v_shape`,
  `micro_harness`. Hỏi qua tin nhắn giữa các session; thao tác đổi trạng thái máy phải qua admin của máy đó.
- Địa chỉ, cổng và tên model của từng endpoint ghi ở `DESIGN.md` mục 7 và `he_thong/samples/`.
- senlab cổng 18300 có thể đang dành riêng cho session khác: hỏi `senlab_admin` trước khi gửi request.
- wee (Ollama): gửi tuần tự; không gửi `options`, `num_ctx`, `keep_alive`, `chat_template_kwargs`.
- Khóa API nằm trong `.env` ở gốc worktree (đã gitignore). Không in khóa, không ghi khóa vào file nào khác.
- Response mẫu lấy từ server thật nằm ở `he_thong/samples/<phần mềm>-<phiên bản>/`; giữ nguyên từng byte.

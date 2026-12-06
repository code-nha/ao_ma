# nhan_vat: coding path

Ghi ngày 2026-11-29. Trạng thái: **tạm chọn, đang khảo sát thêm**. Chưa viết code harness, chưa build hay chạy thử package nào.

## 1. Chọn package cho harness viết bằng Go

| Việc | Package đang xét | Đã biết (theo tài liệu) |
|---|---|---|
| Gọi model qua OpenAI API | [`openai-go`](https://github.com/openai/openai-go) | Trang [thư viện của OpenAI](https://developers.openai.com/api/docs/libraries) liệt Go trong nhóm SDK chính thức. Chưa xem phiên bản, giấy phép và phần gọi tool |
| MCP client | [`modelcontextprotocol/go-sdk`](https://github.com/modelcontextprotocol/go-sdk) | SDK của dự án MCP. Bản ổn định đã thấy: v1.8.0. Mã nguồn mở, repo đang chuyển từ MIT sang Apache-2.0 ([LICENSE](https://raw.githubusercontent.com/modelcontextprotocol/go-sdk/main/LICENSE)) |

Đề xuất cho bản đầu là **không dựng trên Genkit**, tự viết vòng gọi tool và cổng duyệt.

- Plugin MCP của Genkit Go dùng `mark3labs/mcp-go` (theo nhánh main). Nó không có mục cấu hình OAuth, chỉ cho đưa header hoặc `http.Client` riêng, nên có thể phải tự gắn OAuth.
- Vòng gọi tool và phần duyệt tool của Genkit bản Go chưa được kiểm tra.
- Cách lai còn để ngỏ: Genkit lo model và vòng lặp, SDK chính thức lo MCP.

Cần khảo sát với `go-sdk`:

- OAuth phía client được README ghi là **thử nghiệm**.
- SDK không tự lưu token, harness phải viết phần này.
- Tài liệu phần auth đã đọc không nói về PKCE, trong khi metadata của Kling công bố PKCE S256.
- Chưa thử đăng ký client hay đăng nhập vào Kling.

Máy hiện có Go 1.26.6. Chưa kiểm tra phiên bản Go mà hai package yêu cầu.

Phương án đã xem và chưa chọn: **Rust** (`rmcp` là SDK MCP chính thức; không thấy SDK OpenAI chính thức cho Rust; lúc kiểm tra không thấy bộ công cụ Rust trên PATH).

## 2. Go làm harness, gọi nhân vật và Luân hồi như tool

**Không viết lại** phần Python đang có. Harness Go bọc ngoài và gọi nó.

```mermaid
flowchart LR
    M["Model qua OpenAI API<br/>(điều phối)"] <--> H["Harness Go"]
    H --> C["Tool chạy lệnh<br/>(khai trong cấu hình)"]
    H --> S["MCP client"]
    C --> P["Script Python<br/>nhân vật, Luân hồi, vòng ảnh"]
    S --> X["MCP server, ví dụ Kling"]
    P --> G["gemma4:26b qua Ollama"]
```

**Lõi harness** chỉ làm vừa đủ, không biết gì về Kling hay `nhan_vat`. Thêm khả năng bằng tool hoặc MCP.

**Tool chạy lệnh** là một loại tool viết bằng Go, chạy lệnh được khai trong cấu hình. Thêm script mới không phải build lại harness. Mỗi mục gồm tên, mô tả, schema tham số, mẫu lệnh, quyền, thời gian chờ và file kết quả cần trả về.

Ví dụ mẫu lệnh: `python -I -X utf8 luan_hoi.py {char_id} --story {story}`

Chỗ phải cẩn thận:

- Không chạy qua shell, kiểm từng tham số. `char_id` được ghép vào đường dẫn, nên chỉ cho chữ thường, số và `_`.
- Dùng `-X utf8`: cờ `-I` bỏ qua biến môi trường `PYTHON*`.
- Vòng ảnh chạy lâu: hiện tiến độ, đặt thời gian chờ dài, không tự chạy lại.
- Luân hồi ghi đè `LOOK.kb.json` và sổ nét của story: để quyền `ask`, chạy từng job một.
- Chỉ trả cho model mã thoát, đoạn cuối output và đường dẫn file.
- `look_loop.py` phụ thuộc `render_t2i.py` nằm ngoài repo.

**Model bên trong script không đổi:** OpenAI API chỉ để điều phối. `luan_hoi.py` và `look_loop.py` vẫn gọi Gemma qua Ollama. Hiện `nhan_vat` tạm dừng chạy Ollama, nên lúc này chỉ thử nối được bằng `luan_hoi.py --dry`.

**Viết lại từng phần** chỉ khi có lý do cụ thể: cần phát hành một file chạy duy nhất, harness phải can thiệp vào từng bước bên trong script, hoặc phần Python trở thành chỗ khó sửa.

Cách khác để sau: bọc script thành MCP server, khi cần cho Claude Code hoặc client khác dùng chung.

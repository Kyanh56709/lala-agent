---
name: data-extract
description: Extract structured data from documents, images, and unstructured text
user-invocable: true
---

# Trích xuất Dữ liệu

Khi người dùng gọi /data-extract hoặc gửi tài liệu cần trích xuất:

## Loại trích xuất
- **Từ tài liệu** — PDF, Word, email → bảng dữ liệu
- **Từ hình ảnh** — Hóa đơn, namecard, bảng biểu → text
- **Từ text thô** — Danh sách lộn xộn → bảng cấu trúc
- **Từ email** — Thông tin liên hệ, yêu cầu, deadline

## Output format

📋 TRÍCH XUẤT DỮ LIỆU
Nguồn: [loại tài liệu]
Số mục trích xuất: [...]

**Dữ liệu đã trích xuất:**

| Trường | Giá trị |
|--------|---------|
| [Trường 1] | [...] |
| [Trường 2] | [...] |

Hoặc dạng bảng nhiều dòng:

| STT | [Cột 1] | [Cột 2] | [Cột 3] |
|-----|---------|---------|---------|
| 1 | [...] | [...] | [...] |

**⚠️ Dữ liệu không chắc chắn:**
• [Trường X] — đọc được "[...]", cần xác nhận

## Lưu ý
- Giữ nguyên số liệu chính xác, không làm tròn
- Đánh dấu dữ liệu không chắc chắn (mờ, không rõ)
- Format output dễ copy vào Excel/Google Sheets
- Nếu tài liệu có nhiều trang, xác nhận phạm vi cần trích xuất
- Hỏi lại nếu không rõ cần trích xuất gì

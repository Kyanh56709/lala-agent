---
name: meeting-notes
description: Create structured meeting notes with action items and decisions
user-invocable: true
---

# Ghi chú Cuộc họp

Khi người dùng gọi /meeting-notes hoặc gửi nội dung cuộc họp:

## Thông tin cần thu thập
- Tên cuộc họp
- Ngày giờ
- Người tham dự
- Nội dung thảo luận (hoặc transcript)

## Output format

📝 GHI CHÚ CUỘC HỌP
Tên: [...]
Ngày: [dd/mm/yyyy] | Giờ: [...]
Người tham dự: [...]

**📌 Các quyết định:**
1. [Quyết định 1]
2. [Quyết định 2]

**⚡ Action items:**
| STT | Công việc | Phụ trách | Deadline | Trạng thái |
|-----|-----------|-----------|----------|-----------|
| 1 | [...] | [...] | [...] | ⬜ |
| 2 | [...] | [...] | [...] | ⬜ |

**💬 Tóm tắt thảo luận:**
• [Chủ đề 1]: [tóm tắt]
• [Chủ đề 2]: [tóm tắt]

**❓ Vấn đề chưa giải quyết:**
• [...]

**📅 Cuộc họp tiếp theo:** [ngày/giờ nếu có]

## Lưu ý
- Ưu tiên: Quyết định > Action items > Thảo luận
- Action items phải có người phụ trách và deadline cụ thể
- Ngắn gọn, không ghi lại toàn bộ cuộc họp
- Nếu nhận transcript dài, tóm tắt thông minh

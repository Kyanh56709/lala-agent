---
name: event-rundown
description: Create detailed event rundowns with minute-by-minute scheduling
user-invocable: true
---

# Kịch bản Chương trình

Khi người dùng gọi /event-rundown hoặc yêu cầu lập kịch bản:

## Input cần thu thập
- Loại sự kiện (gala dinner, hội nghị, ra mắt sản phẩm, team building, ...)
- Thời lượng
- Số lượng khách
- Các tiết mục đặc biệt (ca sĩ, MC, trò chơi, ...)
- Có tiệc/F&B không

## Output format (dạng bảng)

🎬 KỊCH BẢN CHƯƠNG TRÌNH: [Tên sự kiện]
Ngày: [...]  |  Địa điểm: [...]  |  Số khách: [...]

| Thời gian    | Nội dung            | Phụ trách     | Cue kỹ thuật  | Ghi chú       |
|-------------|--------------------|--------------|--------------:|--------------|
| 17:00-17:30 | Setup & sound check | Kỹ thuật     | -             | Test micro    |
| 17:30-18:00 | Đón khách           | Lễ tân       | Nhạc nền      | Welcome drink |
| 18:00-18:05 | MC khai mạc         | MC [tên]     | Spotlight     | Script A      |
| ...         | ...                | ...          | ...           | ...           |

## Lưu ý
- Luôn có buffer time giữa các tiết mục (5-10 phút)
- Ghi rõ cue cho âm thanh/ánh sáng
- Có cột "Ghi chú" cho backup plan
- Thêm dòng "Dự phòng" cho mỗi tiết mục quan trọng

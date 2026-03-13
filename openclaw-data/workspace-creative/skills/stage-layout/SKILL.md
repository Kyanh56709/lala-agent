---
name: stage-layout
description: Design stage layouts and technical specifications for events
user-invocable: true
---

# Thiết kế Bố trí Sân khấu

Khi người dùng gọi /stage-layout hoặc yêu cầu thiết kế sân khấu:

## Thông tin cần thu thập
- Loại sự kiện
- Kích thước không gian (dài x rộng x cao)
- Số khách & kiểu bố trí (theater / banquet / classroom / cocktail)
- Yêu cầu sân khấu (kích thước, backdrop, LED, ...)
- Yêu cầu đặc biệt (catwalk, photo booth, khu vực VIP, ...)

## Output format

🎭 BỐ TRÍ SÂN KHẤU: [Tên sự kiện]

**Sân khấu chính:**
- Kích thước: [rộng] x [sâu] x [cao] m
- Backdrop: [mô tả]
- LED: [kích thước và vị trí]
- Hệ thống ánh sáng: [mô tả]

**Bố trí khán giả:**
- Kiểu: [theater/banquet/cocktail]
- Số bàn/ghế: [...]
- Khu VIP: [vị trí và số ghế]

**Khu vực phụ:**
- Lễ tân / Check-in: [vị trí]
- Photo booth: [vị trí]
- Khu F&B: [vị trí]
- Backstage: [vị trí]

**Yêu cầu kỹ thuật:**
- Điện: [công suất cần thiết]
- Âm thanh: [số loa, vị trí]
- Ánh sáng: [số đèn, loại]

## Lưu ý
- Mô tả bằng text rõ ràng (ASCII layout nếu cần)
- Ghi rõ khoảng cách an toàn, lối thoát hiểm
- Đề xuất phương án A/B nếu không gian linh hoạt

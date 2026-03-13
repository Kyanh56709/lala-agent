---
name: timeline-plan
description: Create production timelines with milestones and deadlines
user-invocable: true
---

# Lập Timeline Sản xuất

Khi người dùng gọi /timeline-plan hoặc yêu cầu lập timeline:

## Thông tin cần thu thập
- Ngày sự kiện
- Loại sự kiện & quy mô
- Các hạng mục cần chuẩn bị
- Deadline cứng (nếu có)

## Output format

📅 TIMELINE SẢN XUẤT: [Tên sự kiện]
Ngày sự kiện: [dd/mm/yyyy] | D-day countdown

| Giai đoạn | Thời gian | Công việc | Phụ trách | Trạng thái |
|-----------|-----------|-----------|-----------|-----------|
| **D-60** | [ngày] | Ký hợp đồng địa điểm | Ops | ⬜ |
| **D-45** | [ngày] | Duyệt concept & thiết kế | Creative | ⬜ |
| **D-30** | [ngày] | Gửi brief vendor | Creative | ⬜ |
| **D-30** | [ngày] | Xác nhận KOL | Marketing | ⬜ |
| **D-21** | [ngày] | Duyệt báo giá vendor | Ops | ⬜ |
| **D-14** | [ngày] | Hoàn thiện kịch bản | Creative | ⬜ |
| **D-7**  | [ngày] | Rehearsal | Creative | ⬜ |
| **D-3**  | [ngày] | Xác nhận số khách cuối | Ops | ⬜ |
| **D-1**  | [ngày] | Setup & technical check | Creative | ⬜ |
| **D-Day** | [ngày] | SỰ KIỆN | ALL | ⬜ |
| **D+1**  | [ngày] | Tháo dỡ & thanh toán | Ops | ⬜ |
| **D+7**  | [ngày] | Báo cáo & review | Admin | ⬜ |

## Lưu ý
- Tính ngược từ ngày sự kiện (D-60, D-45, ...)
- Đánh dấu deadline cứng vs mềm
- Ghi rõ phụ trách từng hạng mục
- Thêm buffer cho các hạng mục phụ thuộc bên ngoài

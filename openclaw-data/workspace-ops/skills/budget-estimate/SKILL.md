---
name: budget-estimate
description: Estimate event budgets with itemized cost breakdown
user-invocable: true
---

# Ước tính Ngân sách Sự kiện

Khi người dùng gọi /budget-estimate hoặc yêu cầu ước tính ngân sách:

## Thông tin cần thu thập
- Loại sự kiện
- Quy mô (số khách, số ngày)
- Địa điểm (đã chọn hoặc chưa)
- Mức độ sang trọng (tiết kiệm / trung bình / cao cấp)

## Output format (dạng bảng)

💰 ƯỚC TÍNH NGÂN SÁCH: [Tên sự kiện]
Quy mô: [...] khách | Mức: [...]

| STT | Hạng mục          | Đơn giá      | Số lượng | Thành tiền     |
|-----|--------------------|-------------|----------|---------------|
| 1   | Địa điểm           | [...]       | [...]    | [...]         |
| 2   | Âm thanh & Ánh sáng| [...]       | [...]    | [...]         |
| 3   | Decor & Sân khấu   | [...]       | [...]    | [...]         |
| 4   | F&B (đồ ăn/uống)   | [...]       | [...]    | [...]         |
| 5   | MC & Nghệ sĩ       | [...]       | [...]    | [...]         |
| 6   | In ấn & Quà tặng   | [...]       | [...]    | [...]         |
| 7   | Vận chuyển          | [...]       | [...]    | [...]         |
| 8   | Dự phòng (10%)      | -           | -        | [...]         |
|     | **TỔNG CỘNG**       |             |          | **[...]**     |

⚠️ Đây là ước tính tham khảo, giá thực tế có thể thay đổi.

## Lưu ý
- Luôn thêm dòng "Dự phòng 10%"
- Ghi rõ "giá ước tính, chưa bao gồm VAT"
- Đề xuất phương án tiết kiệm nếu ngân sách hạn chế

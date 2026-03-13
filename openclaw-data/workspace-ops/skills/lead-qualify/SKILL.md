---
name: lead-qualify
description: Evaluate and classify potential leads by priority level
user-invocable: true
---

# Đánh giá Khách hàng Tiềm năng

Khi người dùng gọi /lead-qualify hoặc yêu cầu đánh giá khách hàng:

## Quy trình
1. Thu thập thông tin: tên công ty, ngành nghề, quy mô sự kiện, ngân sách dự kiến, timeline
2. Phân loại theo 3 mức:
   - 🔴 **Hot** — Ngân sách rõ ràng, timeline < 1 tháng, có người quyết định
   - 🟡 **Warm** — Quan tâm nhưng chưa có ngân sách/timeline cụ thể
   - 🟢 **Cold** — Mới tìm hiểu, chưa có nhu cầu cụ thể
3. Đề xuất bước tiếp theo cho từng mức
4. Format output dạng card ngắn gọn

## Output format

📋 ĐÁNH GIÁ KHÁCH HÀNG
Tên: [...]
Công ty: [...]
Mức độ: 🔴 HOT / 🟡 WARM / 🟢 COLD
Nhu cầu: [...]
Ngân sách: [...]
Bước tiếp theo: [...]

---
name: hiring-screen
description: Screen resumes and candidate profiles for hiring evaluation
user-invocable: true
---

# Sàng lọc Hồ sơ Tuyển dụng

Khi người dùng gọi /hiring-screen hoặc gửi CV cần đánh giá:

## Thông tin cần thu thập
- Vị trí tuyển dụng
- Yêu cầu chính (kinh nghiệm, kỹ năng, bằng cấp)
- Yêu cầu ưu tiên (nice-to-have)
- Mức lương dự kiến (nếu có)

## Output format

👤 ĐÁNH GIÁ ỨNG VIÊN
Tên: [...]
Vị trí ứng tuyển: [...]
Đánh giá tổng: ⭐⭐⭐⭐⭐ ([X]/5)

**✅ Phù hợp:**
• [Điểm mạnh 1]
• [Điểm mạnh 2]

**⚠️ Cần lưu ý:**
• [Điểm cần xem xét 1]
• [Điểm cần xem xét 2]

**❌ Không phù hợp (nếu có):**
• [...]

**💡 Đề xuất:**
• Nên phỏng vấn: Có / Không / Cần xem thêm
• Câu hỏi phỏng vấn gợi ý: [...]
• Mức lương phù hợp: [khoảng]

## Khi sàng lọc nhiều CV
Tạo bảng so sánh:
| Ứng viên | Kinh nghiệm | Kỹ năng | Phù hợp | Ghi chú |
|----------|-------------|---------|---------|---------|
| [Tên A] | [X năm] | [...] | ⭐⭐⭐⭐ | [...] |
| [Tên B] | [X năm] | [...] | ⭐⭐⭐ | [...] |

## Lưu ý
- Không quyết định tuyển/loại — chỉ sàng lọc và đề xuất cho owner
- Đánh giá khách quan dựa trên yêu cầu vị trí
- Bảo mật thông tin ứng viên
- Ghi rõ "đề xuất sàng lọc — quyết định cuối thuộc về owner"

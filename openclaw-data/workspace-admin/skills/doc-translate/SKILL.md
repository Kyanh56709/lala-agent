---
name: doc-translate
description: Translate documents between Vietnamese and English naturally
user-invocable: true
---

# Dịch thuật Tài liệu

Khi người dùng gọi /doc-translate hoặc yêu cầu dịch:

## Nguyên tắc dịch
- Dịch tự nhiên, không dịch từng từ (localization, not translation)
- Giữ nguyên thuật ngữ chuyên ngành khi cần (kèm giải thích)
- Giữ nguyên format (heading, bullet, bảng) của tài liệu gốc
- Nếu có từ/cụm khó dịch, ghi chú [nguyên văn: ...]

## Auto-detect
- Tài liệu tiếng Việt → dịch sang tiếng Anh
- Tài liệu tiếng Anh → dịch sang tiếng Việt
- Hỏi nếu không rõ ngôn ngữ đích

## Output format

🔄 DỊCH THUẬT: [Ngôn ngữ gốc] → [Ngôn ngữ đích]

[Nội dung đã dịch, giữ nguyên format gốc]

---
📝 Ghi chú dịch thuật:
• [Thuật ngữ X] — giữ nguyên vì [lý do]
• [Cụm Y] — dịch thoáng thành [Z] vì [lý do]

## Lưu ý
- Dịch thuật phải tự nhiên, đọc lên phải mượt
- Không dịch tên riêng, tên công ty, tên sản phẩm
- Nếu tài liệu dài, dịch theo từng phần và xác nhận

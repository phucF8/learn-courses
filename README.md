# learn-courses

Nội dung khóa học cho app học tập. App tải `index.json`, rồi tải các khóa học có `version` mới hơn bản đang lưu trên máy.

## Thêm hoặc sửa khóa học

1. Tạo/sửa file `<id>.json` (tên file trùng với `id` của khóa học).
2. Thêm khóa học vào `index.json`, hoặc **tăng `version`** khi sửa khóa cũ.
3. **Không đổi `id` của thẻ, bài học đã có**: tiến độ học gắn với các `id` này.

## Định dạng khóa học

```json
{
  "id": "ai-co-ban",
  "title": "AI cơ bản",
  "cards": [
    { "id": 1, "front": "Câu hỏi", "back": "Đáp án", "example": "Ví dụ" }
  ],
  "lessons": [
    {
      "id": 1,
      "title": "Tên bài",
      "content": "Nội dung bài giảng (Markdown; công thức LaTeX đặt giữa $…$ hoặc $$…$$)",
      "questions": [
        { "q": "Câu hỏi?", "correct": "Đáp án đúng", "wrong": ["Sai 1", "Sai 2"], "explain": "Vì sao", "hint": "Gợi ý", "skill": "ten-ky-nang" },
        { "type": "input", "q": "Gõ đáp án", "correct": "0,5", "accept": ["0.5"], "skill": "ten-ky-nang" },
        { "type": "multi", "q": "Chọn tất cả đáp án đúng", "correct": ["Đúng 1", "Đúng 2"], "wrong": ["Sai 1"] }
      ]
    }
  ]
}
```

- `type`: bỏ trống = chọn một đáp án; `"input"` = gõ đáp án (`accept`: cách viết khác cũng tính đúng; không phân biệt hoa thường, dấu cách thừa); `"multi"` = chọn nhiều đáp án (`correct` là danh sách).
- `skill`: các câu cùng `skill` là biến thể của một kỹ năng; mỗi lần làm bài chỉ bốc một câu cho mỗi kỹ năng.

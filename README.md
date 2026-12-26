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
        { "q": "Câu hỏi?", "correct": "Đáp án đúng", "wrong": ["Sai 1", "Sai 2"], "explain": "Vì sao", "hint": "Gợi ý" }
      ]
    }
  ]
}
```

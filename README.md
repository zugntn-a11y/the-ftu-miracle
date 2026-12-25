# The FTU Miracle

*This is an independent, student-developed platform and is not officially affiliated with or endorsed by Foreign Trade University.*

Website ôn luyện trắc nghiệm theo môn → chương. Tiến độ của người học được lưu trên trình duyệt của chính họ. Nút **Đồng bộ** trong mỗi chương cho phép chuyển tiến độ sang máy khác bằng mã tiến độ.

## Cấu trúc
- `index.html`: toàn bộ giao diện, dùng chung cho mọi môn.
- `data/catalog.json`: danh mục môn và chương.
- `data/<mã chương>.json`: câu hỏi, đáp án và lời giải của từng chương.
- `data/config.json`: cấu hình do chủ website chỉnh trong trang Quản trị (khoá chương, ẩn câu, bật/tắt ảnh slide, ảnh nền).
- `slides/<mã chương>/`: ảnh minh hoạ của lời giải.
- `bg/`: ảnh nền dải tiêu đề, được tạo khi chủ website tải ảnh lên.
- `fonts/`: font Montserrat dùng cho file PDF.

## Quản trị
Mở `…/#quan-tri`, sau đó dán mã truy cập GitHub có quyền ghi vào repo này. Chỉ người có mã này mới sửa được cấu hình, vì mọi thay đổi đều được ghi thành commit vào repo.

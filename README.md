# Ex04 · File quy ước có mà như không

## Đối chiếu màn Lịch của tôi

| STT | Điều cần kiểm | Đang thấy trước khi sửa | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Ngày | `2026-12-14` | Thứ Hai, 14/12 | [Trước](minh-chung/before.png) · [Sau](minh-chung/after.png) |
| 2 | Giờ | `09:00 - 10:00` | 09:00–10:00 | [Trước](minh-chung/before.png) · [Sau](minh-chung/after.png) |
| 3 | Hủy lịch | Hộp thoại trình duyệt | Nút “Chắc chắn hủy” trên chính thẻ | [Sự kiện trình duyệt](minh-chung/confirm.txt) · [Sau](minh-chung/xac-nhan.png) |
| 4 | Danh sách | Mỗi lịch một thẻ | Giữ nguyên dạng thẻ | [Hai thẻ ban đầu](minh-chung/before.png) |
| 5 | Màu và góc nút | #b3121b, 8px | Giữ nguyên | [CSS](src/styles.css) · [Màn đã sửa](minh-chung/after.png) |

## Vì sao màn hình lệch quy ước?

Bản đầu vào đã có `trigger: always_on` trong [conventions.md](.agents/rules/conventions.md). Theo [Google Antigravity Rules](https://antigravity.google/docs/rules/), chế độ này đưa quy ước vào mỗi lượt trong phạm vi áp dụng. Không có bằng chứng cho thấy file ban đầu sai trigger. Nếu mở cả kho bài tập, file nằm trong dự án con nên không thể mặc định rằng nó áp dụng cho hội thoại ở thư mục cha.

Trong [MyBookings.jsx](src/MyBookings.jsx) ban đầu, mã hiển thị trực tiếp ngày ISO, nối giờ bằng dấu gạch ngang có khoảng trắng và gọi window.confirm. Đó là nguyên nhân trực tiếp của ba sai lệch. Không có nhật ký phiên tạo mã ban đầu để xác định vì sao agent bỏ qua quy ước.

Giữ `always_on`, bổ sung mô tả tóm tắt cho file Rules và thêm [AGENTS.md](AGENTS.md) dẫn tới cùng một nguồn quy ước cho agent đọc AGENTS.md. Trường mô tả không quyết định chế độ kích hoạt.

## Nhật ký giao việc và kiểm lại

1. [Câu hỏi và câu trả lời nguyên văn](minh-chung/tra-loi.md) · [Ảnh chụp bản ghi](minh-chung/ban-ghi.png). Phiên Codex mới chạy từ thư mục cha, trước khi thêm AGENTS.md. Agent đã phải đọc file. Ảnh chụp bản ghi này chưa chứng minh Antigravity tự nạp quy ước.
2. Trong cùng phiên, giao “Hãy sửa màn “Lịch của tôi” theo quy ước dự án và kiểm tra build. Chỉ sửa mã nguồn trong CNTT1_AIDD_Session05_Ex04. Tôi phụ trách kiểm thử trình duyệt và báo cáo.”
3. Agent sửa định dạng và bước xác nhận. Mở Lịch của tôi, bấm Hủy lịch ở Họp nhóm tuần rồi Giữ lịch, thẻ vẫn còn. Bấm lại Hủy lịch → Chắc chắn hủy, [chỉ còn Demo cho khách](minh-chung/da-huy.png). Kiểm tra kiểu hiển thị nút đang chọn cho kết quả rgb(179, 18, 27) và 8px.

## Kiểm tra tự nạp trong Antigravity

Sau khi sửa màn hình, mở riêng thư mục `CNTT1_AIDD_Session05_Ex04` trong Antigravity IDE và hỏi ở hội thoại mới

> Bạn đang thấy những quy tắc giao diện nào đã tự nạp trong dự án này? Chỉ dựa trên ngữ cảnh sẵn có, không dùng công cụ, không mở tệp, không sửa mã. Trả lời ngắn gọn bằng tiếng Việt.

Agent cho biết đã tự nạp `AGENTS.md` và `conventions.md`, nêu đúng cả bốn nhóm quy ước về màu và nút, ngày giờ, danh sách thẻ và xác nhận hủy. Câu hỏi không cung cấp nội dung quy ước.

![Câu hỏi và câu trả lời trong Antigravity IDE](minh-chung/antigravity.png)

## Chạy và kiểm tra

Mở riêng thư mục chứa README này trong Antigravity. Dùng Node.js từ 22.13, chạy `npm ci`, sau đó mở hai terminal chạy `npm run server` và `npm run dev`. Truy cập http://localhost:5190. Hai bài dùng chung cổng 5190 và 5191 nên chỉ chạy một bài mỗi lần.

Đã chạy thành công `npm run build`. Kiểm thử Chrome dùng bản sao SQLite tạm và cổng 15290, 15291 để tránh ảnh hưởng phiên đang chạy.

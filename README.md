# Web demo NASACO (bản thử 1.4.0-rc.6)

Mở demo: https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/lamkhanhn-arch/nasaco-demo/main/blueprint.json

- Chạy WordPress ngay trong trình duyệt (WordPress Playground), không cần cài đặt. Lần mở đầu mất 20–40 giây.
- Mỗi người mở link có một bản riêng; sửa đổi không lưu chung. Form báo giá không gửi email thật.
- Đã đăng nhập sẵn quyền quản trị để thử trình soạn thảo.
- Kho này chỉ chứa 2 tệp zip đã đóng gói và cấu hình demo. Mã nguồn đầy đủ ở kho riêng tư nasaco-website.

## Cập nhật demo (ghi chú kỹ thuật)
Link zip trong blueprint.json trỏ tới đúng mã commit (không trỏ `main`) để trình duyệt và máy chủ đệm không trả về bản cũ. Sau khi đẩy zip mới: lấy mã commit của zip (`git log -1 --format=%H -- nasaco-core.zip`), thay vào 2 link trong blueprint.json, rồi đẩy tiếp.

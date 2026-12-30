# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “Giao review ở hội thoại mới. Lập biên bản ít nhất năm phát hiện, tự tái hiện ít nhất hai. Sửa một lỗi đã tái hiện: test trượt, nguyên nhân, sửa. Refactor một file hoặc hàm khó đọc đã có test (chưa có thì viết test trước), ghi số test trước và sau, bấm thử đường chính.” | Review được giao trong hội thoại riêng, chỉ đọc; phát hiện và bằng chứng sẽ được ghi trong `answers.md`. | Đối chiếu biên bản với mã và kết quả test; tự kiểm tra test đỏ/xanh, toàn bộ suite, build, và luồng API đặt phòng. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Lệnh build ban đầu chưa chạy được vì thư mục `node_modules` chưa có; đây là thiếu dependency môi trường, không phải lỗi mã nguồn.
- Phát hiện bằng cách nào: `npm run build` báo `vite is not recognized`.
- Đã xử lý và kiểm lại ra sao: Chạy `npm ci` theo lockfile, sau đó build thành công. Không thay đổi manifest hoặc nâng phiên bản dependency.

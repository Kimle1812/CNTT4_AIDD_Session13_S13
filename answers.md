# Biên bản review và kết quả bài tập

## 1. Biên bản review

Review được giao trong hội thoại riêng (chỉ đọc). Các vấn đề dưới đây được ghi nhận từ mã nguồn ban đầu; lỗi ngày ở mục 1 đã được sửa sau khi tái hiện. Ba lỗi được tái hiện bằng lệnh/API, các mục còn lại được xác nhận bằng đường đi trong mã hoặc audit dependency.

| # | Mức độ | Phát hiện và ảnh hưởng | Bằng chứng / tái hiện |
|---|---|---|---|
| 1 | Trung bình — đã sửa | `addDaysISO` dùng `Date.UTC`, khiến năm 0001–0099 bị diễn giải thành 1901–1999. Ngày tuần lặp và kiểm tra ngày API bị lệch. | Trước sửa: `node --test tests/date.test.js` thất bại với `Expected '0001-01-02', Actual '1901-01-02'`. Sửa bằng `setUTCFullYear`; regression test hiện qua. |
| 2 | Trung bình | Bộ lọc `/api/rooms?date=...` không kiểm tra ngày. Ngày sai vẫn trả HTTP 200 và báo mọi phòng không có lịch, làm sai thông tin khả dụng. | `GET /api/rooms?date=not-a-date` trả 3 phòng, cả 3 `bookedSlots` rỗng. |
| 3 | Trung bình | API cho đặt lịch ngày đã qua, nhưng API hủy từ chối lịch đã qua. Người dùng có thể tạo lịch không thể hủy. | Tạo lịch `2026-12-29` trả 201; hủy cùng lịch trả 409, `Không thể hủy lịch đã bắt đầu hoặc đã qua`. |
| 4 | Thấp | Tải danh sách phòng trong biểu mẫu không kiểm tra `response.ok`, không bắt lỗi mạng và không đặt thông báo lỗi. Khi API lỗi, ô phòng trống hoặc nhận object lỗi rồi `.map` gây lỗi render. | Đường gọi tại [src/BookingForm.jsx](src/BookingForm.jsx#L22), render danh sách tại [src/BookingForm.jsx](src/BookingForm.jsx#L127); chưa có test UI cho lỗi tải phòng. |
| 5 | Trung bình | API đọc toàn bộ request body vào chuỗi trước khi parse, không giới hạn kích thước. Request quá lớn có thể tiêu thụ bộ nhớ của tiến trình Node. | Đường đọc body tại [server/index.js](server/index.js#L130); đây là phát hiện tĩnh, không gửi payload lớn để tránh gây tải không cần thiết. |
| 6 | Cao khi dev server được mở ra mạng | Dependency dev `vite@7.1.5` thuộc phạm vi advisory Critical của npm audit về Vite dev server network-exposed RCE (GHSA-p4f5-76q4-ffq7). `npm audit --omit=dev` không có lỗ hổng runtime. | `npm audit` báo 1 critical; không nâng dependency trong bài này vì chỉ sửa một lỗi được tái hiện và tránh thay đổi phạm vi. |

## 2. Lỗi được sửa: ngày ISO năm nhỏ hơn 100

- **Test đỏ trước sửa:** thêm test cho `0001-01-01 + 1 ngày` và `0099-12-31 + 1 ngày`; test đầu nhận `1901-01-02` thay vì `0001-01-02`.
- **Nguyên nhân:** `Date.UTC` ánh xạ năm 0–99 thành 1900–1999.
- **Sửa:** khởi tạo `Date`, đặt giờ UTC về 0 và dùng `setUTCFullYear(year, month - 1, day + days)` trong [src/date.js](src/date.js#L7).
- **Kết quả:** test mới qua; toàn bộ suite sau sửa/refactor 28/28.

## 3. Refactor

- Tách việc phân loại tuần trống/bị trùng và việc ghi lịch tuần trong [server/index.js](server/index.js) thành `getWeeklyAvailability` và `insertWeeklyBookings`.
- Đây là luồng tạo lịch lặp đã có test cho kiểm tra số tuần, xung đột một phần, ghi giao dịch và hủy các buổi tiếp theo.
- Số test trước refactor: **28**. Sau refactor: **28**. Không sửa file test trong commit refactor.
- Build production thành công. Luồng đặt phòng chính đã được thử qua API: lấy phòng, tạo lịch, rồi đọc lại lịch theo chủ `Nam`.
- Đã thử mở UI để bấm trực tiếp, nhưng trình duyệt Chrome đang được người dùng thao tác nên Computer Use bị ngắt. Không ghi nhận đây là kiểm thử click-through thành công; bằng chứng hiện có là luồng API.

## 4. Kiểm thử và bằng chứng

- Baseline ban đầu: `npm test` — **27 pass, 0 fail**.
- Test hồi quy trước sửa: `node --test tests/date.test.js` — **7 pass, 1 fail**.
- Sau sửa/refactor: `npm test` — **28 pass, 0 fail**.
- `npm run build` — thành công, Vite transform 34 modules.
- Log rút gọn nằm trong thư mục [evidence/](evidence/).

## 5. Commit

- `96eb244` — test hồi quy (đỏ).
- `6982b30` — sửa xử lý năm ISO nhỏ hơn 100.
- `d04c07e` — refactor luồng đặt lịch tuần, không sửa test.

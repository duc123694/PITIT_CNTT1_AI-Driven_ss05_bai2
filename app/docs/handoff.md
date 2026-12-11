# Bàn giao: đổi giờ lịch đặt phòng

## Thực tế đã làm được
- Giao diện nút "Đổi giờ" và form chọn giờ (`Từ` / `Đến`) ở màn "Lịch của tôi" ([src/MyBookings.jsx](../src/MyBookings.jsx)).
- Kiểm tra cơ bản phía client: yêu cầu đủ giờ bắt đầu/kết thúc và giờ kết thúc phải sau giờ bắt đầu.
- `vite build` chạy không lỗi.

## Chưa xong / Lỗi hiện tại (chức năng đổi giờ CHƯA hoàn thành)
1. **Chưa lưu vào cơ sở dữ liệu:** `saveTimeChange` trong `src/MyBookings.jsx` (dòng 81–95) mới chỉ cập nhật state React cục bộ (`setBookings`), không gọi API. Tải lại trang thì giờ quay về cũ và người khác vẫn thấy giờ cũ.
2. **Chưa có API đổi giờ theo quy tắc hủy cũ + tạo mới:** `server/index.js` chưa có endpoint đổi giờ. Kiểm tra bằng `npm run show:bookings` cho thấy bảng `bookings` không đổi gì (không gán `cancelled_at` cho dòng cũ, không tạo dòng mới).
3. **Chưa kiểm tra trùng giờ khi đổi lịch:** Đổi sang khung giờ trùng cùng phòng, cùng ngày không bị chặn và không báo lỗi.

## Quy tắc nghiệp vụ bắt buộc (đã chốt)
1. Đổi giờ phải được lưu vào cơ sở dữ liệu SQLite (`server/data.db`) để tải lại trang vẫn giữ giờ mới và đồng nghiệp nhìn thấy.
2. Không sửa trực tiếp dòng cũ: đánh dấu hủy lịch cũ bằng cách gán thời điểm vào cột `cancelled_at` và tạo một dòng lịch mới với giờ mới (`cancelled_at` là `NULL`).
3. Nếu giờ mới trùng với lịch khác (chưa bị hủy) cùng phòng, cùng ngày thì trả lỗi (HTTP 409) và hiển thị thông báo lỗi trên form; không hủy lịch cũ và không tạo lịch mới. Lưu ý loại trừ chính lịch đang đổi khi kiểm tra trùng giờ (ví dụ đổi `09:00–10:00` sang `09:30–10:30` không được báo tự trùng với chính nó).

## Việc tiếp theo (ưu tiên theo thứ tự)
1. **Làm trước — hoàn thiện chức năng đổi giờ:**
   - Thêm endpoint đổi giờ trong `server/index.js` (kiểm tra hợp lệ, kiểm tra trùng giờ cùng phòng/cùng ngày trừ chính lịch đang đổi, đánh dấu `cancelled_at` cho dòng cũ và `INSERT` dòng mới).
   - Cập nhật `saveTimeChange` trong `src/MyBookings.jsx` gọi API mới, xử lý trạng thái `savingId`, hiển thị lỗi từ server vào `editError` nếu trùng giờ/lỗi, và cập nhật danh sách lịch với bản ghi mới (bao gồm `id` mới).
   - Kiểm chứng đủ cả 3 quy tắc bằng thao tác thực tế trên trình duyệt và chạy `npm run show:bookings`.
2. **Làm sau (chưa làm lúc này):** Sau khi đổi giờ đã qua đủ 3 quy tắc mới thêm ô tìm kiếm cho danh sách ở màn "Lịch của tôi".

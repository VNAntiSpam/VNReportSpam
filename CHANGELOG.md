# Lịch Sử Phiên Bản — VNReportSpam

## v1.2.0 (2026-12-26)
- Nâng cấp giao diện hiện đại, rộng thoáng, chữ to rõ dễ đọc cho người lớn tuổi (giữ nguyên thao tác tích chọn quen thuộc ở mục **Cuộc gọi**).
- Tự động làm mới danh sách khi có cuộc gọi mới, hỗ trợ kéo xuống để làm mới và bộ lọc 2 tầng gọn gàng theo **Loại số** (*Số máy bàn* / *Số di động*) và **Thời gian** (*Hôm nay* / *Chọn ngày*).
- Tách riêng mục **Đã loại bỏ** lên biểu tượng Thùng rác ở góc trên bên phải để dễ xem và khôi phục, kèm nút **Chọn toàn bộ số lạ bên dưới**.
- Chọn ngay loại báo cáo **Lừa đảo** (`LD`) hoặc **Làm phiền** (`V`) tại thời điểm bấm **Gửi tới 5656**, bổ sung nhiều mẫu làm phiền chi tiết soạn sẵn (nháy máy, thu hồi nợ, gọi AI đòi nợ...).
- Tập trung hoàn toàn vào tổng đài chính thức **`5656`** và gọi thoại **`156`** (bỏ đầu số `9198` và lược bớt mục gọi lặp trong Cài đặt); bổ sung chế độ **Tùy chọn** cho phép tự sửa cú pháp với ký hiệu **`<SDT>`** và nút **Lưu cú pháp**.

## v1.1.0 (2026-12-20)
- Đổi tên chính thức thành **VNReportSpam** (hỗ trợ Android 10 trở lên).
- Hỗ trợ nhận diện **SIM 1 / SIM 2**, lọc cuộc gọi theo từng SIM và chế độ **Tự động gửi đúng SIM đã nhận cuộc gọi**.
- Tự động loại trừ toàn bộ số đã lưu trong Danh bạ khỏi danh sách báo cáo spam.
- Nhận diện đầy đủ **63/63 mã vùng máy bàn `02...`** trên toàn quốc; tách gọn bộ lọc **Số máy bàn** / **Số di động**.
- Thêm thao tác **vuốt từ phải sang trái để Loại bỏ** số khỏi danh sách báo cáo kèm thanh **Hoàn tác** và mục **Đã loại bỏ**.
- Đặt tổng đài **`5656`** làm mặc định và nút **Gọi tổng đài 156 để trực tiếp phản ánh**.
- Thêm tab riêng **Chặn QC** hỗ trợ đăng ký/hủy Danh sách Không quảng cáo (`DK DNC` / `HUY DNC`) gửi `5656` cho SIM 1, SIM 2 hoặc cả 2 SIM.
- Thêm màn hình **Thông tin, Miễn trừ trách nhiệm & Đồng ý điều khoản** hiển thị lần đầu trước khi sử dụng.

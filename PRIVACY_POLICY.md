# Chính Sách Quyền Riêng Tư — VNReportSpam (Privacy Policy)

*Cập nhật lần cuối / Last updated: 2026-12-20*

---

## Tiếng Việt

### 1. Giới thiệu & Tuyên bố độc lập
**VNReportSpam** (`vn.antispam.reporter`) là ứng dụng tiện ích cộng đồng miễn phí giúp người dân Việt Nam nhanh chóng chọn số điện thoại gọi làm phiền (đặc biệt là đầu số máy bàn `02...`) và soạn/gửi tin nhắn phản ánh tới các tổng đài tiếp nhận chính thức (**156**, **5656**, **9198**).

**Tuyên bố miễn trừ:** VNReportSpam là dự án cộng đồng độc lập, **KHÔNG trực thuộc và KHÔNG đại diện cho bất kỳ cơ quan nhà nước hay nhà mạng viễn thông nào**.

### 2. Nguyên tắc "Không thu thập dữ liệu" (100% Ngoại tuyến)
- Ứng dụng **KHÔNG yêu cầu quyền truy cập Internet (`android.permission.INTERNET`)**.
- Mọi dữ liệu (nhật ký cuộc gọi hiển thị trong ứng dụng, danh sách số đã báo cáo, danh sách số đã loại bỏ) đều được xử lý và lưu trữ **cục bộ 100% ngay trên thiết bị của bạn**.
- Chúng tôi **KHÔNG** thu thập, **KHÔNG** truyền tải lên máy chủ, **KHÔNG** bán và **KHÔNG** chia sẻ bất kỳ dữ liệu cá nhân nào cho bên thứ ba.
- Ứng dụng tắt sao lưu đám mây (`android:allowBackup="false"`) để lịch sử báo cáo không tự động đồng bộ ra khỏi điện thoại.
- Thông tin cú pháp phản ánh và đăng ký không quảng cáo được tham khảo từ cổng thông tin `https://nospam.vncert.vn/` của **Cục An ninh mạng (Bộ Công an)**. Người dùng nên cập nhật ứng dụng mới nhất để nhận thay đổi cú pháp (nếu có).

### 3. Mục đích sử dụng các quyền Android
VNReportSpam chỉ sử dụng các quyền sau trực tiếp trên thiết bị khi bạn đồng ý cấp phép:
1. **`READ_CALL_LOG` (Đọc nhật ký cuộc gọi):** Hiển thị các cuộc gọi đến gần đây, tự lọc đầu số máy bàn `02...` và số lạ để người dùng (đặc biệt là người lớn tuổi) chọn số báo cáo nhanh mà không phải tự ghi chép, gõ lại từng chữ số.
2. **`READ_CONTACTS` (Đọc danh bạ):** Chỉ dùng cục bộ trên máy để tự động loại trừ các số đã lưu trong danh bạ (người thân, bạn bè) khỏi danh sách cuộc gọi rác, tránh báo cáo nhầm.
3. **`SEND_SMS` (Gửi tin nhắn SMS — tùy chọn):** Chỉ sử dụng khi người dùng chủ động bật chế độ *"Gửi tin nhắn tự động hàng loạt"* và tự bấm xác nhận gửi tin nhắn phản ánh tới tổng đài đã chọn (`156`, `5656`, `9198`). Chế độ mặc định của ứng dụng là mở sẵn ứng dụng Tin nhắn hệ thống (`smsto:`) để người dùng tự kiểm tra và bấm Gửi.
4. **`READ_PHONE_STATE` (Trạng thái SIM — tùy chọn):** Chỉ dùng để hiển thị danh sách SIM 1 / SIM 2 trên máy 2 SIM khi người dùng chọn SIM gửi trong chế độ gửi tin nhắn tự động.

### 4. Quyền kiểm soát của người dùng
- Bạn có toàn quyền từ chối hoặc thu hồi bất kỳ quyền nào trong phần **Cài đặt > Ứng dụng > VNReportSpam** trên điện thoại.
- Bạn có thể xóa toàn bộ lịch sử báo cáo ngay trong tab **Đã báo cáo** hoặc gỡ cài đặt ứng dụng để xóa sạch toàn bộ dữ liệu cục bộ.

### 5. Liên hệ
Nếu có câu hỏi về chính sách quyền riêng tư, vui lòng mở issue tại trang hỗ trợ chính thức của dự án:  
https://github.com/VNAntiSpam/VNReportSpam

---

## English

### 1. Overview & Non-Affiliation Disclaimer
**VNReportSpam** (`vn.antispam.reporter`) is a free, independent community utility that helps citizens in Vietnam report suspected spam or scam phone calls (especially landline `02...` callers) via SMS/call to official Vietnamese reporting shortcodes (**156**, **5656**, **9198**).

**Disclaimer:** VNReportSpam is an independent open-source utility and is **NOT affiliated with, endorsed by, or representing any government agency or telecommunications carrier**.

### 2. Zero Data Collection (100% Offline)
- The app **does NOT request the `INTERNET` permission**.
- All call log lookups, reported-number history, and dismissed-number lists are processed and stored **strictly on your device**.
- We do **NOT** collect, transmit, sell, or share any personal or device data with any server or third party.
- Android cloud backup is disabled (`android:allowBackup="false"`).

### 3. Permissions Usage
All permissions are used strictly on-device only after explicit user consent:
1. **`READ_CALL_LOG`**: Lists recent incoming/missed calls locally so users can identify unknown or `02...` landline numbers and report them without manual typing.
2. **`READ_CONTACTS`**: Checks locally whether an incoming number is saved in contacts so known contacts are automatically excluded from the spam report list.
3. **`SEND_SMS` (Optional)**: Used only when the user explicitly selects batch SMS mode and taps send to submit user-selected spam reports to official shortcodes (`156`, `5656`, `9198`). The default mode uses the standard `smsto:` intent without sending messages automatically.
4. **`READ_PHONE_STATE` (Optional)**: Lists active SIM slots on dual-SIM devices so the user can choose which SIM sends batch reports.

### 4. Data Deletion & User Control
Users can clear local report history at any time inside the app, revoke permissions in Android Settings, or uninstall the app to remove all locally stored records permanently.

### 5. Contact
For privacy inquiries, please contact the developer via the official support repository:  
https://github.com/VNAntiSpam/VNReportSpam

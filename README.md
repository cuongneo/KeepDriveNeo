<div align="center">
  <img src="images/logo.png" alt="KeepDriveNeo Logo" width="110" />
  <h1>KeepDriveNeo</h1>
  <p><strong>Phần mềm quản lý & chuyển dữ liệu Google Drive / Đa Cloud cho Windows</strong></p>
  <p><em>Tự lưu tiến độ từng file — Chống mất tác vụ khi mất điện — Chuyển trực tiếp trên máy chủ Google (0 tốn mạng)</em></p>

  <p>
    <a href="https://github.com/cuongneo/KeepDriveNeo/releases/latest">
      <img src="https://img.shields.io/github/v/release/cuongneo/KeepDriveNeo?label=Phiên%20bản&color=2563eb&style=for-the-badge" alt="Phiên bản mới nhất" />
    </a>
    <a href="https://github.com/cuongneo/KeepDriveNeo/releases">
      <img src="https://img.shields.io/github/downloads/cuongneo/KeepDriveNeo/total?label=Lượt%20tải&color=16a34a&style=for-the-badge" alt="Tổng lượt tải" />
    </a>
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0284c7?style=for-the-badge&logo=windows" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/Lõi-rclone%20v1.76.1-7c3aed?style=for-the-badge" alt="rclone v1.76.1" />
  </p>

  <h3>
    <a href="https://github.com/cuongneo/KeepDriveNeo/releases/latest">
      ⬇️ TẢI XUỐNG KEEPDRIVENEO v3.1.0 CHO WINDOWS (.EXE)
    </a>
  </h3>
  <p><sub>Miễn phí • Cài đặt 1 chạm • Không quảng cáo • Giao diện 100% tiếng Việt</sub></p>
</div>

---

## Tổng quan tính năng

<div align="center">
  <img src="images/overview_landing.png" alt="Tổng hợp tính năng KeepDriveNeo v3.1.0" width="100%" />
</div>

---

## Tại sao nên dùng KeepDriveNeo?

Nếu bạn từng khó chịu khi đang chuyển hàng chục nghìn file hoặc hàng trăm GB dữ liệu mà **máy tính bị mất điện / tắt đột ngột**, mở lại phần mềm thì **mất sạch hàng đợi**, không biết đã chuyển tới đâu — **KeepDriveNeo** được tạo ra để giải quyết triệt để vấn đề đó:

| Tính năng nổi bật | Chi tiết |
| :--- | :--- |
| **🛡️ Chống mất tác vụ khi mất điện** | Toàn bộ hàng đợi và trạng thái **từng file** được lưu tức thì vào cơ sở dữ liệu nội bộ (SQLite WAL). Mở lại máy là hiện ngay biểu ngữ **Phục hồi phiên**, bấm **Tiếp tục tất cả** chạy tiếp ngay chỗ dở dang. |
| **⚡ Tải nối tiếp từng khối (Byte-level Resume)** | File dung lượng lớn (vài chục GB) bị rớt mạng ở 85% sẽ nối tiếp từ 85%, không phải tải lại từ 0%. |
| **☁️ Chuyển Drive ↔ Drive 0 tốn mạng** | Hỗ trợ chế độ chuyển trực tiếp giữa hai máy chủ Google (**Server-Side Copy**), không đi qua đường truyền mạng nhà bạn, siêu nhanh và không ngốn băng thông. |
| **⏳ Tự nhận hạn mức 750GB/ngày** | Khi tài khoản Google Drive chạm mốc tải lên 750GB/ngày, phần mềm tự động tạm dừng thông minh, đếm ngược và tự chạy tiếp sau 24 giờ. |
| **🌐 Đa dịch vụ Cloud & Shared Drive** | Quản lý cùng lúc **Máy tính cục bộ, Google Drive, Shared Drive (Bộ nhớ dùng chung), OneDrive, Dropbox, MEGA, WebDAV, SFTP** và **Két mã hóa AES-256 (Crypt)**. |
| **🧰 Bộ Công cụ Pro tích hợp sẵn** | So sánh 2 bên, Đồng bộ 2 chiều, Tìm file trùng lặp, Quét dung lượng thư mục, Kiểm tra toàn vẹn (MD5/SHA1), Đặt lịch tự động, Tắt máy khi xong hết, Gửi thông báo về điện thoại (Telegram / Discord). |
| **🎨 Giao diện hiện đại 2 chế độ Sáng/Tối** | 2 cửa sổ song song, hỗ trợ nhiều Tab, nút đảo 2 bên, thanh kéo chỉnh kích thước linh hoạt, menu chuột phải chuẩn Windows, xem trước nhanh (phím `Space`) và khóa ứng dụng bằng mã PIN. |

---

## Hình ảnh giao diện thực tế

### 1. Giao diện chính 2 cửa sổ (Chế độ Tối) & Hàng đợi thông minh
<img src="images/01_main_dual_pane.png" alt="Giao diện chính 2 cửa sổ KeepDriveNeo" width="100%" />

### 2. Phục hồi sau mất điện & Thống kê lưu lượng 750GB/ngày
<img src="images/02_recovery_stats.png" alt="Phục hồi phiên và thống kê lưu lượng 750GB" width="100%" />

### 3. Bảng điều khiển Đa Cloud & Bộ Công cụ Pro
<img src="images/03_multicloud_pro.png" alt="Bảng điều khiển đa cloud và công cụ Pro" width="100%" />

### 4. Chế độ Sáng (Light Mode), Menu chuột phải & Xem trước nhanh
<img src="images/04_light_mode_preview.png" alt="Chế độ sáng và xem trước nhanh" width="100%" />

---

## Hướng dẫn cài đặt (Windows 10 / 11)

1. Bấm vào nút **[Tải xuống KeepDriveNeo v3.1.0](https://github.com/cuongneo/KeepDriveNeo/releases/latest)** và tải file `KeepDriveNeo_Setup_v3.1.0.exe`.
2. Mở file vừa tải để cài đặt (chỉ mất vài giây, tự tạo biểu tượng ngoài màn hình Desktop và Start Menu).
3. **Lưu ý về cảnh báo Windows SmartScreen:**  
   Vì phần mềm phát hành miễn phí chưa mua chứng chỉ ký số thương mại, lần đầu mở bộ cài Windows có thể hiện bảng xanh *"Windows protected your PC"*.  
   👉 Bạn chỉ cần bấm **More info** *(Thông tin thêm)* → chọn **Run anyway** *(Vẫn chạy)* để tiến hành cài đặt bình thường.

---

## Mẹo tối ưu tốc độ Google Drive (Khuyên dùng)

### 1. Chuyển giữa 2 tài khoản Google Drive **không tốn mạng** (Server-Side Copy)
- Trước khi sao chép từ **Drive A → Drive B**, hãy mở Google Drive A trên web và **Chia sẻ (Share)** thư mục nguồn sang email của **Drive B** với quyền **Người xem (Viewer)**.
- Khi chuyển trong KeepDriveNeo, phần mềm sẽ tự nhận diện và chạy trực tiếp trên máy chủ Google (hiện nhãn `⚡ Máy chủ Google (0 tốn mạng)`), tốc độ cực cao và không dùng băng thông mạng nhà bạn.

### 2. Tạo Google Client ID riêng để chạy siêu mượt (tránh giới hạn API chung)
- Mặc định bạn có thể đăng nhập Google Drive ngay lập tức.
- Tuy nhiên, nếu thường xuyên chuyển hàng chục nghìn file nhỏ, bạn nên tự tạo **Google Client ID & Client Secret** miễn phí trên Google Cloud Console rồi dán vào mục **Cài đặt** trong KeepDriveNeo (trong phần mềm đã có sẵn hướng dẫn từng bước).

---

## Câu hỏi thường gặp (FAQ)

<details>
<summary><strong>1. Đang chuyển dở mà mất điện hoặc tắt máy thì có bị mất tác vụ không?</strong></summary>

Không. KeepDriveNeo lưu trạng thái từng file vào cơ sở dữ liệu ngay lập tức. Khi mở lại phần mềm, bạn chỉ cần bấm **Tiếp tục tất cả** — các file đã xong sẽ được bỏ qua, file đang dở sẽ chạy tiếp.
</details>

<details>
<summary><strong>2. Chuyển file Google Drive bị chạm mốc 750GB/ngày thì sao?</strong></summary>

Đây là giới hạn tải lên mỗi ngày của Google cho mỗi tài khoản. KeepDriveNeo sẽ tự động phát hiện, tạm dừng tác vụ và đếm ngược 24 giờ để tự chạy tiếp mà bạn không cần canh chừng.
</details>

<details>
<summary><strong>3. Dữ liệu và tài khoản của tôi có đi qua máy chủ trung gian nào không?</strong></summary>

Không. KeepDriveNeo chạy 100% cục bộ trên máy tính của bạn, kết nối trực tiếp tới các nhà cung cấp Cloud (Google, Microsoft, Dropbox, MEGA...) thông qua lõi `rclone` chuẩn nguồn mở.
</details>

---

## Tác giả & Liên hệ

- **Tác giả:** NeoC
- **Website:** [cuongthethoi.com](https://cuongthethoi.com)
- **Báo lỗi / Đề xuất tính năng mới:** Mở mục [Issues tại đây](https://github.com/cuongneo/KeepDriveNeo/issues)

---

## Bản quyền & Ghi nhận

- **KeepDriveNeo** được phát hành miễn phí cho mục đích sử dụng cá nhân và công việc. Xem thêm trong tệp [LICENSE](LICENSE).
- Phần mềm sử dụng lõi truyền tải **[rclone](https://rclone.org/)** (phát hành theo giấy phép **MIT License**).

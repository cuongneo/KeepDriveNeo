# Chính sách Bảo mật & Quyền riêng tư · Security & Privacy Policy

**KeepDriveNeo** được xây dựng với nguyên tắc **100% xử lý cục bộ trên lõi mã nguồn mở Rclone (MIT License), không qua máy chủ trung gian và miễn phí 100% trọn đời**.

---

## 🇻🇳 Cam kết Bảo mật & Quyền riêng tư (Tiếng Việt)

1. **100% Cục bộ — Không máy chủ trung gian (Zero Middleman):**
   - Toàn bộ quá trình đăng nhập OAuth (Google Drive, OneDrive, Dropbox...) và truyền tải dữ liệu diễn ra trực tiếp giữa máy tính Windows / macOS của bạn và nhà cung cấp Cloud chính chủ thông qua lõi **[rclone](https://rclone.org/)** (MIT License).
   - KeepDriveNeo **không** thu thập, **không** gửi token hay nội dung file về bất kỳ máy chủ bên thứ ba nào.
2. **Bảo vệ dữ liệu & thông tin xác thực trên máy:**
   - File cấu hình tài khoản (`rclone.conf`) và cơ sở dữ liệu tiến độ (`drivekeeper.db` — SQLite WAL) được ghi nguyên tử (atomic write + `fsync`) và khóa quyền truy cập riêng chủ tài khoản bằng **Windows ACL (`icacls`)** hoặc **POSIX `0700` / `0600`** trên macOS.
   - Mật khẩu kho mã hóa Crypt, NAS/SMB, SFTP, WebDAV, MEGA được làm rối qua `stdin` (`rclone obscure -`), không bao giờ xuất hiện trên dòng lệnh tiến trình.
   - Bản sao lưu `.kdnbackup` được mã hóa bằng **PBKDF2-HMAC-SHA256 (120.000 vòng) + SHA256-CTR + HMAC-SHA256**, kèm giới hạn dung lượng chống giải nén quá tải (Zip Bomb).
3. **Chống tấn công cục bộ & mạng:**
   - Giao diện máy chủ cục bộ chỉ lắng nghe trên `127.0.0.1`, xác thực bằng **Session Token 256-bit (`HttpOnly; SameSite=Strict`)** kèm **mã khởi động dùng 1 lần (`?kdn_init=`)**, khóa chặt `Host` / `Origin` / `Sec-Fetch-Site` chống DNS Rebinding & CSRF, tắt Swagger/ReDoc/OpenAPI nội bộ.
   - Hỗ trợ khóa ứng dụng bằng **mã PIN 4–8 số** (băm PBKDF2-SHA256 100.000 vòng, khóa cưỡng chế HTTP `423 Locked` ở tầng backend và chống dò mã `429`).
   - Bảo vệ **Content-Security-Policy (CSP)**, thoát HTML chống DOM XSS, trung hòa **CSV Formula Injection** khi xuất Excel, kiểm tra nghiêm ngặt chống **SSRF** (chặn IPv4 nội bộ, IPv6, IPv4-mapped IPv6, IP dạng decimal/octal/hex, DNS trỏ về nội bộ và chặn redirect độc hại) cho Webhook và Kéo URL.
   - Kiểm soát tên tài khoản Cloud, mã file Google Drive (`file_id` / `revision_id`) và đường dẫn ổ đĩa ảo để ngăn chặn triệt để chèn tham số dòng lệnh (`rclone` argument injection) và mở đường dẫn trái phép.
4. **Bộ cài sạch & Kiểm tra toàn vẹn (SHA-256):**
   - Từ **v3.3.8**, bộ cài Windows sử dụng chuẩn **Inno Setup 6** (không dùng PyInstaller `--onefile`, không nén UPX, đầy đủ Windows Version Info) giúp sạch cảnh báo nhận diện nhầm diệt virus; trên macOS được ký ad-hoc `codesign --force --deep --sign -` và kiểm chứng kiến trúc thật.
   - Luôn tải từ kênh chính thức [GitHub Releases](https://github.com/cuongneo/KeepDriveNeo/releases/latest) hoặc [keepdriveneo.cuongthethoi.com](https://keepdriveneo.cuongthethoi.com) và đối chiếu **SHA-256** công bố.

---

## 🇬🇧 Security & Privacy Policy (English)

1. **100% Local Execution — Zero Middleman Servers:**
   - All OAuth logins and cloud transfers happen directly between your Windows / macOS machine and your cloud provider via the open-source **[rclone](https://rclone.org/)** core (MIT License). KeepDriveNeo never routes tokens, credentials, or files through third-party servers.
2. **Local Credential & Data Protection:**
   - `rclone.conf` and `drivekeeper.db` (SQLite WAL) use atomic writes with `fsync` and are restricted to owner-only access via **Windows ACL (`icacls`)** and **macOS `0700`/`0600`**.
   - Credentials for Crypt, SMB/NAS, SFTP, WebDAV, and MEGA are obscured via `stdin` (`rclone obscure -`) rather than process argv.
   - Encrypted `.kdnbackup` archives use **PBKDF2-HMAC-SHA256 (120k iterations) + SHA256-CTR + HMAC-SHA256** with decompression size limits.
3. **Runtime & Network Hardening:**
   - Local API binds strictly to `127.0.0.1` with a 256-bit `HttpOnly; SameSite=Strict` session token, one-time launch nonce, strict `Host`/`Origin`/`Sec-Fetch-Site` enforcement, disabled OpenAPI docs, optional backend-enforced PIN lock (`423`/`429`), CSP, DOM XSS escaping, CSV formula neutralization, strict SSRF filtering (IPv4/IPv6/obfuscated IP/DNS/redirects), and strict validation of remote names, Drive IDs, and mount targets.
4. **Clean Installer Packaging & Integrity (SHA-256):**
   - Starting in **v3.3.8**, Windows installers are built with standard **Inno Setup 6** (no PyInstaller `--onefile`, no UPX, full Version Info) to avoid antivirus false positives. macOS `.dmg` builds are deep ad-hoc signed and architecture-verified.
   - Always verify downloads against official SHA-256 checksums on [GitHub Releases](https://github.com/cuongneo/KeepDriveNeo/releases/latest) or [keepdriveneo.cuongthethoi.com](https://keepdriveneo.cuongthethoi.com).

---

## 📬 Báo cáo lỗ hổng bảo mật / Reporting a Vulnerability

- **GitHub Issues / Security Advisories:** [github.com/cuongneo/KeepDriveNeo/issues](https://github.com/cuongneo/KeepDriveNeo/issues)
- **Email bảo mật / Security Contact:** `keepdriveneo@gmail.com` · **Author:** NeoC ([cuongthethoi.com](https://www.cuongthethoi.com))

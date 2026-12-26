# 🚀 Waydroid One-Click Installer & Uninstaller / Trình Cài Đặt & Gỡ Bỏ Waydroid Một Chạm

> A smart, zero-question, fully automated Bash script to install, optimize, repair, and cleanly uninstall Waydroid on Linux (heavily optimized for BigLinux, Manjaro, Arch, Debian/Ubuntu, and Fedora).
Một kịch bản Bash thông minh, tự động hoàn toàn và không hỏi rườm rà giúp cài đặt, tối ưu, sửa lỗi và gỡ bỏ sạch sẽ Waydroid trên Linux (tối ưu hóa chuyên sâu cho BigLinux, Manjaro, Arch, Debian/Ubuntu và Fedora).

---

✨ Key Features / Tính Năng Nổi Bật

---

• ⚡ True One-Click Toggle / Chuyển Đổi Một Chạm Thông Minh

Automatically detects your system state: installs everything if Waydroid is missing, or performs a clean uninstallation if it is already installed—no interactive prompts required.
Tự động nhận diện trạng thái hệ thống: cài đặt toàn bộ nếu chưa có Waydroid, hoặc gỡ bỏ sạch sẽ nếu đã cài—hoàn toàn không làm phiền người dùng bằng các câu hỏi xác nhận.

• 🎮 Smooth Display via Nested Compositor (cage) / Hiển Thị Mượt Mà Qua cage

Eliminates screen tearing, freezing, and graphical glitches on KDE/KWin by automatically wrapping Waydroid and all individual Android app shortcuts inside a nested cage compositor.
Loại bỏ tình trạng đứng hình, vỡ hình trên KDE/KWin bằng cách tự động bọc Waydroid và toàn bộ lối tắt ứng dụng Android bên trong trình kết hợp lồng cage.

• 🛍️ Built-in Google Play & ARM Translation / Tích Hợp Sẵn Google Play & Lớp Dịch ARM

Automatically sets up Google Play Services (GAPPS) and configures the right ARM translation layer (libndk for AMD CPUs, libhoudini for Intel CPUs) via waydroid_script.
Tự động thiết lập Google Play (GAPPS) và cấu hình đúng lớp dịch kiến trúc ARM (libndk cho CPU AMD, libhoudini cho CPU Intel) thông qua waydroid_script.

• 📱 Double-Click APK Installer & Auto-Signer / Nhấp Đúp Cài APK & Tự Động Ký Số

Associates .apk files so you can double-click to install them directly from your file manager. Includes automatic ZIP structure repair and local debug signing (uber-apk-signer), plus per-app mouse-to-touch emulation.
Liên kết tệp .apk để bạn nhấp đúp cài trực tiếp từ trình quản lý tệp. Tích hợp sẵn công cụ tự sửa cấu trúc ZIP hỏng, tự ký chữ ký số (uber-apk-signer) và bật giả lập chuột thành cảm ứng cho từng ứng dụng.

• 💾 Offline Local Store & Resume Support / Kho Lưu Trữ Cục Bộ & Hỗ Trợ Cài Tiếp

Caches downloaded system images, waydroid_script, and archives into a local store/ directory for instant offline reinstalls, and automatically resumes from the exact step if an installation is interrupted.
Lưu trữ bộ nhớ đệm cho ảnh hệ thống, waydroid_script và các gói tải về vào thư mục store/ để cài lại siêu tốc mà không cần tải lại, đồng thời tự động tiếp tục từ đúng bước bị gián đoạn nếu quá trình cài gặp sự cố.

• 🩺 Self-Healing & Built-in Doctor / Tự Động Sửa Lỗi & Công Cụ Chẩn Đoán

Automatically resolves common roadblocks like dnsmasq port 53 conflicts, missing kernel PSI boot parameters (psi=1 for XanMod kernels), Android keystore permission loops, and adds a Waydroid repair entry directly to your application menu.
Tự động xử lý các lỗi kinh điển như xung đột cổng 53 của dnsmasq, thiếu tham số kernel PSI (psi=1 cho kernel XanMod), lỗi vòng lặp khởi động do sai quyền keystore, đồng thời tạo sẵn mục Sửa lỗi Waydroid ngay trong menu ứng dụng.

• 🧹 Clean & Safe Uninstallation / Gỡ Bỏ Sạch Sẽ & An Toàn

Reverts system changes (GRUB parameters, systemd drop-ins, repositories, temporary dependencies) and wipes leftover root-owned Android data while preserving your store/ cache for future use.
Hoàn tác mọi thay đổi hệ thống (tham số GRUB, cấu hình systemd, kho phần mềm, gói phụ thuộc tạm) và dọn sạch dữ liệu Android còn sót lại nhưng vẫn giữ nguyên kho store/ cho lần dùng sau.

---

🚀 Quick Start / Hướng Dẫn Sử Dụng Nhanh

---

1. Make it executable & run / Cấp quyền thực thi và chạy:
   
```bash
chmod +x waydroid-installer.sh
./waydroid-installer.sh
  ```

(Or simply double-click the script from your file manager—it will automatically open a terminal window.)
(Hoặc chỉ cần nhấp đúp vào tệp script trong trình quản lý tệp—nó sẽ tự động mở cửa sổ terminal.)

2. Run again to uninstall / Chạy lại lần nữa để gỡ bỏ:
   
Executing the exact same script when Waydroid is already installed will cleanly remove it.
Chạy lại chính script này khi Waydroid đã được cài đặt sẽ tự động gỡ bỏ toàn bộ.

---

🛠️ CLI Options / Các Tùy Chọn Dòng Lệnh Nâng Cao

---

• --check — Check system compatibility without installing anything / Kiểm tra độ tương thích của hệ thống mà không cài đặt gì.

• --doctor — Diagnose and repair Waydroid after a system or kernel update / Kiểm tra và sửa lỗi Waydroid sau khi cập nhật hệ thống hoặc kernel.

• --fresh — Clear saved progress and start a fresh installation / Xóa trạng thái cài đặt cũ và bắt đầu cài mới từ đầu.

• --resume — Resume an interrupted installation / Tiếp tục quá trình cài đặt bị gián đoạn trước đó.

• --fake-touch <package> — Enable mouse-to-touch emulation for a specific Android package / Bật giả lập chuột thành cảm ứng cho một gói ứng dụng cụ thể.

• --update-helpers — Refresh launcher scripts, APK handler, and shortcuts without reinstalling / Cập nhật các script phụ trợ, trình cài APK và lối tắt mà không cần cài lại Waydroid.

• --fix-keystore — Fix Android boot loops caused by keystore file ownership (add --wipe to reset keystore) / Sửa lỗi Android khởi động lại liên tục do sai quyền tệp keystore (thêm --wipe để đặt lại).

• --diag — Generate a comprehensive diagnostic log file for troubleshooting / Xuất tệp log chẩn đoán chi tiết để phục vụ gỡ lỗi.

---

📋 Requirements / Yêu Cầu Hệ Thống
---

• Supported Distros / Bản phân phối hỗ trợ: BigLinux, Manjaro, Arch Linux, Debian, Ubuntu, Linux Mint, Fedora (pacman, apt, or dnf).

• Architecture / Kiến trúc: x86_64 / amd64 or aarch64.

• Session / Phiên đồ họa: Wayland session (WAYLAND_DISPLAY active).

• Hardware / Phần cứng: At least 8 GB of free disk space and 4 GB RAM recommended.

---

Download

https://github.com/dinoking-iot/Waydroid-One-Click-Installer-Uninstaller/releases/tag/installWaydroid02122026

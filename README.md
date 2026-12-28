<div align="center">
<h1>🤖 Waydroid One-Click Installer & Uninstaller</h1>
<p>
<img src="https://img.shields.io/badge/Platform-BigLinux_%7C_Arch_%7C_Debian_%7C_Fedora-1793D1?style=for-the-badge&logo=linux&logoColor=white" alt="Platform" />
<img src="https://img.shields.io/badge/Android-Google_Play_%2B_ARM-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
<img src="https://img.shields.io/badge/Display-Wayland_%2B_Nested_Cage-1D99F3?style=for-the-badge&logo=wayland&logoColor=white" alt="Display" />
 <img src="https://img.shields.io/github/v/release/dinoking-iot/waydroid-one-click-installer-uninstaller?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" /> 
<img src="https://img.shields.io/badge/Core-Pure_Bash_Automation-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Core" />
<img src="https://img.shields.io/badge/Mode-Zero_Question_Toggle-orange?style=for-the-badge" alt="Mode" />
</p>
</div>

> EN: A zero-question, fully automated Bash script that installs, optimizes, repairs, and cleanly removes Waydroid on Linux with built-in Google Play, ARM translation, and smooth nested display support.

> VI: Kịch bản tự động hóa hoàn toàn và không hỏi rườm rà giúp cài đặt, tối ưu, sửa lỗi và gỡ bỏ sạch sẽ Waydroid trên Linux kèm sẵn Google Play, lớp dịch ARM và hiển thị mượt mà.

---

📊 Technical Specs / Thông số kỹ thuật

---

• Supported Distros / Hệ điều hành: BigLinux, Manjaro, Arch Linux, Debian, Ubuntu, Linux Mint, and Fedora (Hỗ trợ các trình quản lý gói pacman, apt và dnf)

• Architecture / Kiến trúc: x86_64 (amd64) and aarch64 (Tự động chọn libndk cho CPU AMD và libhoudini cho CPU Intel)

• Session & Display / Phiên đồ họa: Wayland session with automatic nested cage compositor wrapping (Khắc phục triệt để đứng hình và vỡ hình trên KDE/KWin)

• Hardware & Storage / Phần cứng & Lưu trữ: At least 8 GB free disk space and 4 GB RAM recommended (Có sẵn thư mục store/ lưu đệm bộ cài ngoại tuyến)

---

✨ Key Highlights / Điểm nổi bật

---

• Smart One-Click Toggle / Chuyển đổi một chạm thông minh: Detects whether Android is already set up on your machine to either install the full stack or remove it cleanly without prompts. (Tự nhận diện trạng thái máy để tự động cài đặt toàn bộ hoặc gỡ sạch mà không hiện bảng hỏi rườm rà.)

• Smooth Nested Display / Hiển thị lồng ghép mượt mà: Wraps Android windows and desktop app icons inside a nested compositor so graphics run smoothly on KDE without tearing or freezing. (Bọc cửa sổ ứng dụng trong trình kết hợp lồng giúp chạy mượt mà trên giao diện KDE, tránh đứng hay vỡ hình.)

• Google Services & CPU Translation / Dịch vụ Google & Lớp dịch CPU: Configures Google Play alongside the matching ARM translation library for AMD or Intel processors automatically. (Tự động cài kho ứng dụng Google và chọn đúng thư viện tương thích kiến trúc chip AMD hoặc Intel.)

• Double-Click Package Installer / Nhấp đúp cài tệp ứng dụng: Links Android package files in your file manager with automatic archive repair, local signing, and touch emulation. (Cho phép nhấp đúp cài trực tiếp tệp ứng dụng, kèm tự sửa lỗi nén, ký số cục bộ và giả lập cảm ứng.)

• Offline Cache & Auto-Healing / Lưu đệm ngoại tuyến & Tự sửa lỗi: Keeps downloaded images locally for fast offline setups while resolving port conflicts, kernel flags, and permission loops automatically. (Lưu sẵn gói tải về để cài lại không cần mạng, đồng thời tự khắc phục xung đột cổng mạng, tham số nhân và lỗi vòng lặp.)

---

🚀 Installation Guide / Hướng dẫn cài đặt

---

1. Download Package / Tải gói cài đặt: Grab the latest script from the Releases section on the right sidebar. (Tải tệp kịch bản mới nhất từ mục Releases phía cột bên phải.)

2. Launch Setup / Khởi chạy cài đặt: Double-click the script in your file manager, or grant execute permission and run ./waydroid-installer.sh inside a terminal. (Nhấp đúp tệp trong trình quản lý tệp, hoặc cấp quyền thực thi và chạy qua cửa sổ dòng lệnh.)

3. Toggle or Repair / Gỡ bỏ hoặc Sửa lỗi: Run the same file again anytime to uninstall cleanly, or pass flags like --doctor, --check, and --resume for diagnostics. (Chạy lại chính tệp đó bất cứ lúc nào để gỡ bỏ sạch sẽ, hoặc dùng thêm các tham số chẩn đoán khi cần.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/Waydroid-One-Click-Installer-Uninstaller/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_RELEASE-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest Release" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi:  

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Run the script with --diag to export a system report and share it on GitHub Issues or with the community at facebook.com. (Chạy kèm tham số xuất báo cáo hệ thống và gửi tại mục GitHub Issues hoặc nhóm hỗ trợ trên Facebook.)

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!

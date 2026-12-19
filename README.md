<p align="center">
  <img src="assets/icon.png" alt="Virtual Master Icon" width="96" />
</p>

# Virtual Master v3.0 (Android APK)

[English Version](md-en.md)

Ứng dụng Android APK đóng gói từ HTML/JS (`virtual master.html`), mô phỏng launcher máy ảo với 4 app hệ thống, kho 50 app trên Play Store, lưu trạng thái qua `localStorage` và mini 3D scene bằng Three.js (fallback Canvas 2D).

## Cấu trúc chính

* `virtual master.html`: Launcher VM, tạo/xóa máy ảo (`Android 7.1.2`, `9.0`, `12.0`), desktop, floating ball và 54 app tương tác.
* `assets/icon.png`: Icon ứng dụng.
* `*.png`: Icon các app trong thư mục gốc (`ICON_DIR = './'`).

## Build & Chạy

* Đóng gói `virtual master.html` + các file `.png` bằng công cụ HTML to APK.
* Dữ liệu máy ảo, app đã cài, ghi chú, chat và streak lưu cục bộ trong `localStorage` (`vm_master_v3_50apps_full_v1`).

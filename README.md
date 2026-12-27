# Trang và bản đồ công khai

Danh mục các trang và bản đồ quy hoạch được chia sẻ công khai.

Xem tại: https://khogao.github.io/public/

## Danh mục (6 trang đang phát hành)

### Quy hoạch toàn TP.HCM (QĐ 7308 · QĐ 1125)
- [Tra cứu Thông tin Quy hoạch TP.HCM 2026 (Kiểu TTQH)](https://khogao.github.io/public/ttqh-hcm/) — `ttqh-hcm/`
- [Bản đồ Quy hoạch TP.HCM 100 năm & 2040–2060 — Pro Studio](https://khogao.github.io/public/qh-tphcm-pro/) — `qh-tphcm-pro/`
- [Danh mục Tổng hợp 350 Dự án Nghị quyết 171 TP.HCM](https://khogao.github.io/public/nq171-danh-muc.html) — `nq171-danh-muc.html`

### Khu Đô thị Mới Thủ Thiêm
- [Bản đồ Quy hoạch Thủ Thiêm — Phân khu 1/2000 & QĐ 7308](https://khogao.github.io/public/thu-thiem/) — `thu-thiem/`
- [Bản đồ Quy hoạch Thủ Thiêm — QH100 Pro Studio](https://khogao.github.io/public/qh100-pro/) — `qh100-pro/`

### Mạng lưới Metro & TOD
- [Bản đồ Mạng lưới Metro & TOD TP.HCM — QHC 2026 Pro Studio](https://khogao.github.io/public/metro-tod-qhc2026-pro/) — `metro-tod-qhc2026-pro/`

## Điều kiện bắt buộc trước khi xuất bản

1. **Đa độ phân giải & đa tỷ lệ màn hình (Bắt buộc):** Mọi trang/bản đồ đều phải chạy tốt, `0px` tràn ngang và `0px` chồng lấn từ **iPhone dọc/ngang** (`375×667`, `390×844`, `844×390`), **iPad dọc/ngang** (`768×1024`, `1024×768`), **PC/Mac tiêu chuẩn** (`1440×900`, `1920×1080`) cho tới **Ultrawide 21:9 & Super-Ultrawide 32:9** (`2560×1080`, `3440×1440`, `3840×1080`+). Bản đồ Leaflet phải tự `invalidateSize()` khi xoay/đổi cỡ màn hình và dùng chung `assets/leaflet-1.9.4/`.
2. **An toàn dữ liệu công khai:** Mọi tệp HTML trước khi đưa vào đây phải qua kiểm định `qa_map.py --public` (`0` rò rỉ nội bộ) và `node --check` (`0` lỗi JS).
3. **Thêm một mục:** Thêm một dòng `<li><a href="địa chỉ">Tên trang</a></li>` vào danh sách trong `index.html`.

Lưu ý: Mọi thứ trong kho này ai cũng xem được, kể cả lịch sử các bản cũ.

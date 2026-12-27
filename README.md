# Trang và bản đồ công khai

Danh mục các trang và bản đồ quy hoạch được chia sẻ công khai.

Xem tại: https://khogao.github.io/public/

## Danh mục (7 trang đang phát hành)

### Toàn TP.HCM
- [TTQH TP.HCM](https://khogao.github.io/public/hcm-ttqh/) — `hcm-ttqh/`
- [TP.HCM 100 năm](https://khogao.github.io/public/hcm-100/) — `hcm-100/`
- [Bản đồ NQ 171](https://khogao.github.io/public/nq171-map/) — `nq171-map/`
- [Danh mục NQ 171](https://khogao.github.io/public/nq171-list/) — `nq171-list/`

### Thủ Thiêm
- [Thủ Thiêm 1/2000](https://khogao.github.io/public/thu-thiem/) — `thu-thiem/`
- [Thủ Thiêm 100 năm](https://khogao.github.io/public/thu-thiem-100/) — `thu-thiem-100/`

### Metro và TOD
- [Metro-TOD TP.HCM](https://khogao.github.io/public/metro-tod/) — `metro-tod/`

Địa chỉ cũ (`ttqh-hcm/`, `qh-tphcm-pro/`, `qh100-pro/`, `metro-tod-qhc2026-pro/`, `nq171-danh-muc.html`) tự chuyển sang địa chỉ mới.

## Điều kiện bắt buộc trước khi xuất bản

1. **Đa độ phân giải & đa tỷ lệ màn hình (Bắt buộc):** Mọi trang/bản đồ đều phải chạy tốt, `0px` tràn ngang và `0px` chồng lấn từ **iPhone dọc/ngang** (`375×667`, `390×844`, `844×390`), **iPad dọc/ngang** (`768×1024`, `1024×768`), **PC/Mac tiêu chuẩn** (`1440×900`, `1920×1080`) cho tới **Ultrawide 21:9 & Super-Ultrawide 32:9** (`2560×1080`, `3440×1440`, `3840×1080`+). Bản đồ Leaflet phải tự `invalidateSize()` khi xoay/đổi cỡ màn hình và dùng chung `assets/leaflet-1.9.4/`.
2. **An toàn dữ liệu công khai:** Mọi tệp HTML trước khi đưa vào đây phải qua kiểm định `qa_map.py --public` (`0` rò rỉ nội bộ) và `node --check` (`0` lỗi JS).
3. **Thêm một mục:** Thêm một dòng `<a class="card" href="địa chỉ">...</a>` vào danh sách trong `index.html`.

Lưu ý: Mọi thứ trong kho này ai cũng xem được, kể cả lịch sử các bản cũ.

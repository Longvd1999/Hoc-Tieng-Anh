# English Log – bản v1 (PWA)

Thư mục `app/`: `index.html` (toàn bộ app), `manifest.webmanifest`, `sw.js`, `icon.svg`.

## Chạy thử trên máy tính
```powershell
cd "d:\OneDrive\Vũ Đức Long\2.Documents\12.Learn English\app"
python -m http.server 8080
```
Mở http://localhost:8080 (localhost được phép dùng micro và service worker).

## Cài lên điện thoại Android
Ghi âm và cài PWA **bắt buộc có HTTPS**. Cách dễ nhất:
1. Đưa thư mục `app/` lên **GitHub Pages** hoặc **Netlify Drop** (kéo thả thư mục, miễn phí).
2. Mở link bằng Chrome trên điện thoại → ⋮ → **Thêm vào màn hình chính**.
3. Vào ⚙️ → bấm **Bật thông báo**.

## Đã có trong v1
- Bấm giờ (tiếp tục được khi tắt/mở lại app), chọn bước Nghe/Nhại/Thuộc/Quay/Kiểm tra, giữ sáng màn hình
- Thanh tiến độ ngày có mốc 30 và mục tiêu (mặc định 45)
- Quản lý bài + link + tick 4 bước; ghi âm gắn vào bài (xóa được); ảnh tờ chép (nén 1400px, JPEG 0.75)
- Kiểm tra: số câu đúng / tổng + ảnh; sổ lỗi 2 ô
- Chuỗi ngày: ≥ 15 phút/ngày, nghỉ tối đa 2 ngày liên tiếp; phiên vắt qua nửa đêm được tách theo ngày
- Lịch ôn: khi tick cả Thuộc + Quay → nhắc ôn sau 7 / 14 / 30 ngày
- Giao diện tối, Việt/Anh, giờ nhắc mặc định 06:30 và 21:00 (chỉnh được), banner nhắc khi mở app
- Sao lưu / khôi phục file .json (kèm ảnh + ghi âm)

## Lưu ý
- Thông báo của PWA chỉ là best-effort; nên đặt thêm báo thức điện thoại.
- Chưa kiểm thử trên thiết bị thật (chưa có Node để lint). Dùng thử vài ngày rồi ghi lỗi/ý sửa vào `KeHoach_App_HocTiengAnh.md`.

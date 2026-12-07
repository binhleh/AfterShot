# AfterShot

**Một bộ màu cho cả loạt ảnh.** Chọn một tone, áp cho mọi tấm vừa chụp rồi lưu về máy, trong vài chục giây thay vì ngồi chỉnh từng tấm.

AfterShot chạy ngay trên trình duyệt, cài được như một ứng dụng (PWA) và có cả bản Android. Ảnh được xử lý hoàn toàn trên thiết bị của bạn, không tải lên máy chủ nào.

---

## Vì sao dùng AfterShot

- **Nhanh.** Thêm ảnh, bấm một bộ màu, lưu. Không cần đăng ký, không cần tài khoản.
- **Chỉnh hàng loạt.** Chọn nhiều ảnh cùng lúc, áp cùng một tone cho cả bộ, rồi tải về từng ảnh hoặc gói trong một tệp `.zip`.
- **Riêng tư.** Ảnh không rời khỏi máy bạn. Dùng được cả khi không có mạng.
- **Dùng ở đâu cũng được.** Điện thoại, máy tính bảng hay máy tính, trên trình duyệt hoặc cài thành app.

## 57 bộ màu, chia theo cảm xúc

Mỗi bộ màu có bảng bốn màu kèm mã màu, xếp từ đậm đến nhạt, để nhìn là biết ảnh sẽ ra sao. Các bộ được thiết kế khác nhau rõ rệt, không có hai bộ nào na ná nhau.

| Nhóm | Số bộ | Tinh thần |
| --- | --- | --- |
| **Cơ bản** | 13 | Tone sạch, tự nhiên, dùng hằng ngày |
| **Điện ảnh** | 10 | Mỗi bộ một họ màu riêng: Teal Orange, Neon Nights, Desert Gold, Emerald Code, Silver Bleach, Blue Hour, Crimson Room, Candy Pop, Toxic Bloom, Rose Gold |
| **Film** | 8 | Hạt film, màu phai và độ ấm của phim chụp |
| **Xmas** | 6 | Ấm, lấp lánh cho mùa lễ hội |
| **Du lịch** | 10 | 5 bộ tone núi (sương lạnh, rừng thông, tuyết, đồng cỏ vàng, hoàng hôn) và 5 bộ tone biển (ngọc lam, nắng vàng, đại dương sâu, hoàng hôn rực, vịnh tím) |
| **Leica** | 10 | Tông màu đậm chất máy ảnh Leica |

Thích bộ nào đó nhưng muốn chỉnh thêm? Bấm **Nâng cao**, chỉnh xong có thể lưu thành bộ màu riêng của bạn.

## Tính năng

**Chỉnh màu**
- **Bộ màu dựng sẵn**: bấm là áp, xem ngay trước và sau.
- **Nâng cao**: gom mọi thanh chỉnh vào một chỗ, sắp theo thứ tự chỉnh ảnh thường dùng.
  - *Ánh sáng*: phơi sáng, độ sáng, tương phản, vùng sáng, vùng tối.
  - *Màu sắc*: bão hòa, độ ấm, tông màu, nhuộm màu.
  - *Da mặt*: **làm mịn da** tự nhận vùng có màu da, làm mờ mụn, vết thâm và da không đều nhưng vẫn giữ nét mắt, môi, tóc.
  - *Hiệu ứng*: làm nét, phai màu, tối góc, hạt film.
- **Hoàn tác / làm lại** nhiều bước, cùng nút so sánh nhanh với ảnh gốc.

**Hoàn thiện ảnh**
- **Tách nền**: để trong suốt, thay bằng màu nền, làm mờ nền hoặc giữ ảnh gốc.
- **Cắt và xoay**: cắt theo tỉ lệ 1:1, 4:5, 3:4, 9:16, 3:2, 16:9 hoặc tự do, xoay 90°, chỉnh nghiêng, dọc, ngang.
- **Tạo khung thông tin**: thêm khung kèm logo hãng máy ảnh hoặc điện thoại và thông số chụp đọc từ chính ảnh.
- **Nén và đổi kích thước** ảnh, không cần áp bộ màu.

**Lưu ảnh**
- Lưu từng ảnh hoặc cả loạt trong một tệp `.zip`.
- Bản Android lưu thẳng vào Thư viện (`Pictures/AfterShot`), có nút Chia sẻ riêng khi cần gửi đi.

## Cài đặt

**Trên web (PWA)**: mở trang AfterShot, bấm **Cài ứng dụng** để thêm vào màn hình chính.

**Android**: tải bản mới nhất tại
[`AfterShot.apk`](https://github.com/binhleh/AfterShot/releases/latest/download/AfterShot.apk).
Bản app tự cập nhật nội dung khi bạn mở, chỉ cần cài lại APK khi có thông báo "Cần cài APK mới".

Chỉ riêng bản Android có thêm **chụp bằng máy ảnh ngay trong app**, thấy trực tiếp bộ màu trên khung ngắm rồi mới bấm chụp.

---

## Dành cho người phát triển

AfterShot là một tệp HTML duy nhất cùng `looks.js` (dữ liệu bộ màu), bọc bằng Capacitor 7 cho Android.

```
www/                  Giao diện web (index.html, looks.js, sw.js, ota.js, ...)
tools/patch-android.js  Thêm plugin lưu ảnh vào Thư viện cho bản Android
tools/make-version.js   Tạo www/version.json cho cập nhật OTA
.github/workflows/    apk.yml (build APK) và ota.yml (tạo version.json)
```

- **Cập nhật nội dung (OTA)**: sửa `www/index.html` hoặc `www/looks.js`, commit và push. Workflow `ota.yml` tự tạo `www/version.json`, **không sửa tay tệp này**. App Android nhận bản mới ở lần mở kế tiếp.
- **Cần APK mới** khi đổi phần native (Java, Manifest, plugin Capacitor, icon): tăng `aftershotShell` trong `package.json` và `shell` trong `www/ota-config.js`, rồi chạy workflow `apk.yml`.
- **Thêm hoặc sửa bộ màu**: chỉnh `www/looks.js`. Mỗi bộ có các tham số `exposure`, `contrast`, `highlights`, `shadows`, `saturation`, `warmth`, `tint`, `fade`, `vignette`, `grain`, `sharpen`, cùng `cine` (độ mạnh nhuộm màu) với `sh` và `hl` (góc màu cho vùng tối và vùng sáng).

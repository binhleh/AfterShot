<p align="center"><img src="docs/banner.jpg" alt="AfterShot"></p>

# AfterShot

**Một bộ màu cho cả loạt ảnh.** Chọn một bộ màu, áp cho tất cả ảnh vừa chụp, lưu về máy. Mọi thứ xử lý ngay trên thiết bị, ảnh không tải lên đâu cả.

## Vì sao dùng AfterShot

- **Tiện:** thêm cả loạt ảnh, bấm một bộ màu là xong, không cần chỉnh từng tấm.
- **Màu đẹp:** 57 bộ màu được chọn để khác biệt rõ, không có bộ nào na ná nhau.
- **Giữ chất lượng:** mở ảnh gốc, xuất JPEG 95, mở được file RAW của nhiều hãng.
- **Chạy mọi nơi:** web (PWA), Android (APK), tự cập nhật qua mạng.

## Các bộ màu

Mỗi ô là dải màu thật của bộ màu, từ vùng tối đến vùng sáng.

![Điện ảnh](docs/dien-anh.jpg)
![Du lịch](docs/du-lich.jpg)

| Nhóm | Số bộ | Các bộ màu |
|---|---|---|
| Cơ bản | 13 | Original, Garden Fresh, Cloud Linen, Wild Honey, Clear Sky, Quiet Earth, Midnight Moss, Cold Steel, Electric Y2K, Classic Mono, Deep Teal, Burnt Umber, Ripe Plum |
| Điện ảnh | 10 | Teal Orange, Neon Nights, Desert Gold, Emerald Code, Silver Bleach, Blue Hour, Crimson Room, Candy Pop, Toxic Bloom, Rose Gold |
| Film | 8 | Golden Reel, Old Roll, Soft Portrait, Forest Stock, Vivid Chrome, Tungsten Glow, Expired Rose, Silver Grain |
| Xmas | 6 | Santa Red, Pine Frost, Snow Globe, Candle Cabin, Gingerbread, Holly Berry |
| Du lịch | 10 | Alpine Mist, Pine Forest, Snow Peak, Golden Meadow, Dusk Summit, Turquoise Lagoon, Sunlit Shore, Deep Ocean, Sunset Blaze, Twilight Bay |
| Leica | 10 | M Classic, Red Dot, Summicron Natural, Noctilux Glow, Monochrom, Mono Contrast, Eternal, Vivid M, Street Rangefinder, Heritage Chrome |

## Tính năng

- **Nâng cao** (một nút duy nhất): Ánh sáng, Màu sắc, Da mặt (làm mịn da), Hiệu ứng, sắp xếp theo thứ tự chỉnh hợp lý.
- Tách nền, cắt xoay, tạo khung.
- Lưu bộ màu riêng của bạn.
- Zoom khi chỉnh, kéo để di chuyển.

## Mở ảnh gốc, giữ chất lượng

- Ảnh RAW (DNG, CR2/CR3, NEF, ARW, RAF, ORF, RW2, PEF, 3FR, IIQ... và hầu hết định dạng khác) được giải mã thật bằng LibRaw chạy ngay trên máy, ảnh không gửi đi đâu. Nếu giải mã không được thì dùng ảnh xem trước nhúng trong file.
- Giới hạn kích thước xuất: 48 MP (máy tính), 24 MP (Android), 16 MP (iOS).
- Xuất JPEG chất lượng 95.

## Cài đặt

Dùng trên web, hoặc cài APK cho Android. Bản web tự cập nhật (OTA) khi có version mới trên repo này.

## Cho nhà phát triển

- Bộ màu nằm trong `www/looks.js`, sửa file này là thêm hoặc đổi được bộ màu.
- Chạy `node tools/make-version.js` để tạo `www/version.json` trước khi đẩy bản mới.
- Đổi code Java/native cần build lại APK, còn sửa phần web thì cập nhật OTA.

## Thư viện bên thứ ba

- [libraw-wasm](https://github.com/ybouane/LibRaw-Wasm) (ISC), gồm LibRaw (LGPL 2.1 / CDDL 1.0) và LittleCMS (MIT), nằm trong `www/vendor/libraw/`.

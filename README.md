# Corne Keyboard – ZMK Firmware

Cấu hình firmware [ZMK](https://zmk.dev) cho bàn phím **Corne (crkbd)** không dây, 42 phím (6 cột × 3 hàng + 3 phím ngón cái mỗi bên).

Cấu hình gốc lấy từ [mctechnology17/zmk-config](https://github.com/mctechnology17/zmk-config) và chỉ giữ lại phần dành cho Corne.

> 📖 **Mới bắt đầu?** Đọc [HUONG_DAN.md](HUONG_DAN.md). File này giải thích tác dụng của từng file và cách tự đổi phím từng bước.

## Phần cứng được hỗ trợ

| Mạch (board)         | Màn hình                  | Kiểu kết nối                      |
|----------------------|---------------------------|-----------------------------------|
| `nice_nano_v2`       | nice!view hoặc OLED       | Trái làm "trung tâm" (central)    |
| `puchi_ble_v1`       | nice!view hoặc OLED       | Trái làm "trung tâm" (central)    |
| `nice_nano_v2`/`puchi_ble_v1` | nice!view hoặc OLED | Dùng dongle: hai nửa đều là "peripheral" |
| `seeeduino_xiao_ble` | Không có / OLED           | Làm dongle cắm USB                |

## Sơ đồ phím mặc định

![keymap](keymap-drawer/corne.svg)

- **BAS** (layer 0): chữ cái QWERTY.
- **LOW** (layer 1, giữ phím `LWR`): số, phím mũi tên, đổi profile Bluetooth (BT1–BT5, BTCLR).
- **RAI** (layer 2, giữ phím `RSE`): ký tự đặc biệt `! @ # $ % ^ & * ( ) - = [ ] \ ...`.

## Cách lấy firmware (không cần cài gì trên máy)

1. Sửa file trong thư mục `config/` (xem [HUONG_DAN.md](HUONG_DAN.md)), rồi commit và push lên GitHub.
2. Mở tab **Actions** của repo và chờ job **Build** chạy xong (biểu tượng ✅ xanh).
3. Bấm vào lần chạy đó, kéo xuống mục **Artifacts** để tải file `firmware.zip`.
4. Giải nén, chọn đúng file `.uf2` theo mạch và màn hình của bạn, ví dụ:
   - `nice_corne_left_view.uf2` + `nice_corne_right_view.uf2` (nice!nano + nice!view)
   - `nice_corne_left_oled.uf2` + `nice_corne_right_oled.uf2` (nice!nano + OLED)

## Cách nạp firmware (flash)

1. Cắm nửa **trái** vào máy tính bằng cáp USB.
2. Bấm nút reset **2 lần thật nhanh**. Máy tính sẽ hiện một ổ đĩa USB mới (ví dụ `NICENANO`).
3. Kéo thả file `..._left_....uf2` vào ổ đĩa đó. Bàn phím tự khởi động lại.
4. Làm tương tự với nửa **phải** bằng file `..._right_....uf2`.

### Khi hai nửa không kết nối được với nhau

1. Nạp `nice_settings_reset.uf2` (hoặc `puchi_`/`xiao_` tùy mạch) vào **cả hai nửa**.
2. Nạp lại firmware trái và phải như bình thường.
3. Bấm reset cả hai nửa **cùng lúc**.

## Cấu trúc thư mục

```
config/          ← NƠI BẠN SỬA: keymap, tùy chọn, danh sách module
boards/          ← định nghĩa phần cứng (thường không cần sửa)
snippets/        ← gói cấu hình bổ sung (RGB)
build.yaml       ← danh sách bản firmware cần build
.github/         ← GitHub Actions tự build firmware
keymap-drawer/   ← ảnh sơ đồ phím (tự sinh)
```

Mô tả chi tiết từng file có trong [HUONG_DAN.md](HUONG_DAN.md).

## Tài liệu tham khảo

- Tài liệu ZMK: https://zmk.dev/docs
- Danh sách mã phím: https://zmk.dev/docs/codes
- Các behavior (`&kp`, `&mo`, `&lt`, `&mt`...): https://zmk.dev/docs/keymaps/behaviors
- Sửa keymap trực tiếp bằng giao diện (ZMK Studio): https://zmk.studio
- Vẽ sơ đồ keymap: https://github.com/caksoylar/keymap-drawer

# Hướng dẫn cho người mới: Firmware ZMK cho Corne

File này viết cho người **chưa biết gì về code bàn phím**. Bạn chỉ cần đọc phần 1 và 3 là đã tự đổi phím được.

---

## 1. Hiểu nhanh cách hoạt động

```
Bạn sửa file trong config/  ──push──▶  GitHub Actions tự build  ──▶  tải file .uf2  ──▶  kéo thả vào bàn phím
```

- **ZMK** là phần mềm (firmware) chạy bên trong con chip của bàn phím.
- Bạn **không cần cài gì** trên máy. GitHub sẽ build giúp bạn mỗi khi bạn push code.
- Kết quả build là các file `.uf2`. Mỗi nửa bàn phím được nạp một file riêng.

Hầu như lúc nào bạn cũng chỉ sửa **2 file**:

| Muốn làm gì                         | Sửa file              |
|-------------------------------------|-----------------------|
| Đổi vị trí phím, thêm layer, thêm combo | `config/corne.keymap` |
| Bật/tắt tính năng (sleep, RGB, màn hình, Bluetooth…) | `config/corne.conf` |

---

## 2. Tác dụng của từng file

### 📁 `config/`: nơi bạn tùy chỉnh

| File | Tác dụng | Có nên sửa? |
|------|----------|-------------|
| `corne.keymap` | **Sơ đồ phím**: phím nào nằm ở đâu, có bao nhiêu layer | ✅ Thường xuyên |
| `corne.conf` | **Tùy chọn tính năng**: dòng nào bắt đầu bằng `#` là đang tắt (comment), bỏ `#` để bật | ✅ Thỉnh thoảng |
| `west.yml` | Danh sách "thư viện" cần tải khi build: ZMK v0.3.0 và các module màn hình (nice_oled, nice_epaper, dongle_display…) | ⚠️ Chỉ khi muốn nâng phiên bản ZMK hoặc thêm module |
| `config_keymap-drawer.yaml` | Cấu hình kiểu dáng ảnh sơ đồ phím | ❌ Không cần |

### 📄 File ở thư mục gốc

| File | Tác dụng | Có nên sửa? |
|------|----------|-------------|
| `build.yaml` | **Danh sách firmware cần build.** Mỗi khối `- board: ... shield: ...` tạo ra một file `.uf2`. Hiện chỉ build cho nice!nano v2 + OLED | ⚠️ Khi đổi tên Bluetooth, bật RGB hoặc đổi phần cứng |
| `README.md` | Giới thiệu repo | Tùy ý |
| `HUONG_DAN.md` | File bạn đang đọc | Tùy ý |
| `.gitignore`, `.gitattributes` | Cấu hình git | ❌ |
| `LICENSE` | Giấy phép MIT của bản gốc | ❌ |

### 📁 `.github/workflows/`: máy build tự động

| File | Tác dụng |
|------|----------|
| `build.yml` | Mỗi lần push, GitHub đọc `build.yaml` rồi build firmware. Kết quả nằm ở tab **Actions → Artifacts** |
| `keymap-drawer.yaml` | Khi bạn sửa `corne.keymap`, nó tự vẽ lại ảnh `keymap-drawer/corne.svg` và commit vào repo |

### 📁 `boards/shields/corne/`: mô tả phần cứng Corne

> Các file này nói cho ZMK biết **chân nào của chip nối với hàng hoặc cột phím nào**. Bạn chỉ sửa khi tự làm mạch khác.

| File | Tác dụng |
|------|----------|
| `Kconfig.shield` | Đăng ký tên các shield: `corne_left`, `corne_right`, `corne_left_peripheral`, `corne_dongle_xiao`, `corne_dongle_pro_micro` |
| `Kconfig.defconfig` | Cài đặt mặc định: tên Bluetooth, nửa nào là "central" (nửa kết nối với máy tính), bật màn hình… |
| `corne.dtsi` | Phần chung cho cả hai nửa: ma trận phím 6 cột × 4 hàng, sơ đồ vị trí, cấu hình màn hình OLED |
| `corne_left.overlay` / `corne_right.overlay` | Chân GPIO các **cột** của nửa trái/phải (hai nửa đấu dây ngược nhau) |
| `corne_left.conf` / `corne_right.conf` | Tùy chọn riêng của từng nửa |
| `corne_left_peripheral.*` | Nửa trái ở chế độ **dùng dongle**: lúc đó nửa trái không phải trung tâm nữa |
| `corne_dongle_xiao.*` / `corne_dongle_pro_micro.*` | **Dongle**: một mạch thứ 3 cắm USB vào máy, hai nửa phím kết nối qua nó. Cách này tiết kiệm pin hơn |
| `corne.keymap` (trong thư mục này) | Keymap dự phòng. File **`config/corne.keymap` được ưu tiên hơn**, nên đừng sửa file này |
| `corne.conf` (trong thư mục này) | Config mặc định của shield, `config/corne.conf` sẽ ghi đè lên |
| `corne.zmk.yml` | Thông tin mô tả shield (tên, tính năng) |
| `boards/nice_nano*.overlay` | Cấu hình đèn RGB khi dùng nice!nano |

### 📁 `boards/*.overlay` (ngoài `shields/`)

Cấu hình đèn LED RGB (chân dữ liệu, SPI) cho từng loại mạch: `nice_nano_v2`, `puchi_ble_v1`, `seeeduino_xiao_ble`, `nrfmicro`…

### 📁 `snippets/rgb-config/`

Một "gói" bật RGB underglow. Bản build nào trong `build.yaml` có dòng `snippet: rgb-config` sẽ dùng gói này.

### 📁 `zephyr/module.yml`

Khai báo thư mục này là một module, để ZMK tìm thấy `boards/` và `snippets/`. **Đừng xoá.**

### 📁 `keymap-drawer/`

Ảnh `corne.svg` và file `corne.yaml` do workflow tự sinh. Không cần sửa tay.

---

## 3. Cách tùy chỉnh keymap (`config/corne.keymap`)

### 3.1. Đọc hiểu keymap

```c
default_layer {
    display-name = "BAS";
    bindings = <
&kp TAB    &kp Q  &kp W  &kp E     &kp R  &kp T        &kp Y    &kp U  &kp I      &kp O    &kp P     &kp BSPC
&kp LCTRL  &kp A  &kp S  &kp D     &kp F  &kp G        &kp H    &kp J  &kp K      &kp L    &kp SEMI  &kp SQT
&kp LSHFT  &kp Z  &kp X  &kp C     &kp V  &kp B        &kp N    &kp M  &kp COMMA  &kp DOT  &kp FSLH  &kp ESC
                         &kp LGUI  &mo 1  &kp SPACE    &kp RET  &mo 2  &kp RALT
    >;
};
```

- Mỗi `&...` là **một phím**, xếp đúng thứ tự từ trái sang phải, từ trên xuống dưới.
- Mỗi layer **luôn có đủ 42 phím**: 3 hàng × 12, cộng 6 phím ngón cái. Thiếu hoặc thừa một phím là build lỗi.
- Khoảng trắng và xuống dòng chỉ để dễ nhìn, ZMK không quan tâm.
- Dòng bắt đầu bằng `//` là ghi chú.

Vị trí các phím:

```
 0  1  2  3  4  5        6  7  8  9 10 11
12 13 14 15 16 17       18 19 20 21 22 23
24 25 26 27 28 29       30 31 32 33 34 35
         36 37 38       39 40 41
```

### 3.2. Các "behavior" hay dùng

| Cú pháp | Ý nghĩa | Ví dụ |
|---------|---------|-------|
| `&kp X` | Nhấn phím X | `&kp A`, `&kp ENTER`, `&kp LC(C)` (Ctrl+C) |
| `&mo N` | **Giữ** để vào layer N, thả ra thì quay về | `&mo 1` |
| `&lt N X` | **Giữ** thì vào layer N, **nhấn nhanh** thì gõ X | `&lt 1 SPACE` |
| `&mt MOD X` | **Giữ** thì là phím bổ trợ (Ctrl/Shift…), **nhấn nhanh** thì gõ X | `&mt LCTRL ESC` |
| `&tog N` | Bật/tắt layer N (bấm một lần thì ở luôn layer đó) | `&tog 3` |
| `&to N` | Chuyển hẳn sang layer N | `&to 0` |
| `&trans` | "Trong suốt": dùng phím của layer bên dưới | |
| `&none` | Phím không làm gì | |
| `&bt BT_SEL 0` | Chọn thiết bị Bluetooth số 1 (đếm từ 0) | `BT_SEL 0`…`BT_SEL 4` |
| `&bt BT_CLR` | Xoá ghép nối của profile Bluetooth đang chọn | |
| `&out OUT_USB` / `&out OUT_BLE` | Chuyển giữa USB và Bluetooth | |
| `&rgb_ug RGB_TOG` | Bật/tắt đèn RGB | |
| `&mkp LCLK` / `&mkp RCLK` | Click chuột trái / phải | |
| `&mmv MOVE_LEFT` | Di chuyển con trỏ chuột (`MOVE_UP`, `MOVE_DOWN`, `MOVE_RIGHT`) | |
| `&sys_reset` | Khởi động lại bàn phím | |
| `&bootloader` | Vào chế độ nạp firmware (thay cho bấm reset 2 lần) | |
| `&studio_unlock` | Mở khoá ZMK Studio | |

**Phím bổ trợ:** `LCTRL` `LSHFT` `LALT` `LGUI` (phím Windows/Cmd); bên phải là `RCTRL` `RSHFT` `RALT` `RGUI`.
**Tổ hợp:** `LC(x)` = Ctrl+x, `LS(x)` = Shift+x, `LA(x)` = Alt+x, `LG(x)` = Win+x. Ví dụ `&kp LC(LS(ESC))` = Ctrl+Shift+Esc.

📚 Tra **tên các phím**: https://zmk.dev/docs/codes

### 3.3. Ví dụ 1: Đổi Tab thành Esc

Sửa dòng đầu tiên trong `default_layer`:

```diff
- &kp TAB    &kp Q  &kp W ...
+ &kp ESC    &kp Q  &kp W ...
```

### 3.4. Ví dụ 2: Giữ Space để vào layer số, nhấn nhanh vẫn ra Space

```diff
-                          &kp LGUI  &mo 1  &kp SPACE    ...
+                          &kp LGUI  &mo 1  &lt 1 SPACE  ...
```

### 3.5. Ví dụ 3: Home-row mods (A = Shift khi giữ, S = Ctrl…)

```c
&kp LCTRL  &mt LSHFT A  &mt LCTRL S  &mt LALT D  &mt LGUI F  &kp G   ...
```

### 3.6. Ví dụ 4: Thêm layer mới (layer 3)

1. Copy một khối layer có sẵn, dán xuống dưới `raise_layer`, rồi đổi tên:

```c
        adjust_layer {
            display-name = "ADJ";
            bindings = <
&bootloader &none &none &none &none &none     &none &none &none &none &none &bootloader
&bt BT_CLR  &bt BT_SEL 0 &bt BT_SEL 1 &bt BT_SEL 2 &none &none     &rgb_ug RGB_TOG &rgb_ug RGB_EFF &none &none &none &none
&none       &none &none &none &none &none     &out OUT_USB &out OUT_BLE &none &none &none &sys_reset
                        &trans &trans &trans     &trans &trans &trans
            >;
        };
```

2. Layer được đánh số theo **thứ tự xuất hiện trong file**: BAS = 0, LOW = 1, RAI = 2, ADJ = 3.
3. Đặt một phím `&mo 3` ở đâu đó để vào layer này. Cách khác là dùng *conditional layer*: giữ LOW + RAI cùng lúc sẽ vào ADJ. Thêm khối sau vào trong `/ { ... }`, ngang hàng với `keymap`:

```c
    conditional_layers {
        compatible = "zmk,conditional-layers";
        tri_layer {
            if-layers = <1 2>;
            then-layer = <3>;
        };
    };
```

> ⚠️ Các khối `extra_1`, `extra_2`, `extra_3` có `status = "reserved"` là chỗ trống để **ZMK Studio** dùng khi bạn thêm layer bằng giao diện. Hãy đặt layer mới của bạn **phía trên** chúng.

### 3.7. Ví dụ 5: Combo (nhấn 2 phím cùng lúc ra phím khác)

Thêm vào trong `/ { ... }`, ngang hàng với `keymap`:

```c
    combos {
        compatible = "zmk,combos";
        combo_esc {
            timeout-ms = <50>;
            key-positions = <1 2>;      // Q + W  (xem bảng vị trí ở 3.1)
            bindings = <&kp ESC>;
        };
    };
```

### 3.8. Ví dụ 6: Macro (một phím gõ cả chuỗi)

```c
    macros {
        email: email {
            compatible = "zmk,behavior-macro";
            #binding-cells = <0>;
            bindings = <&macro_tap &kp T &kp E &kp S &kp T>;
        };
    };
```

Sau đó dùng `&email` trong keymap như một phím bình thường.

---

## 4. Cách tùy chỉnh `config/corne.conf`

Quy tắc: `TEN_TUY_CHON=y` là **bật**, `=n` là **tắt**. Thêm `#` ở đầu dòng thì dòng đó bị bỏ qua và ZMK dùng giá trị mặc định.

| Tuỳ chọn | Tác dụng |
|----------|----------|
| `CONFIG_ZMK_SLEEP=y` | Tự ngủ sâu khi không dùng (tiết kiệm pin, bấm phím để đánh thức) |
| `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=900000` | Sau bao nhiêu mili giây thì ngủ (900000 = 15 phút) |
| `CONFIG_BT_CTLR_TX_PWR_PLUS_8=y` | Tăng công suất Bluetooth (sóng khoẻ hơn, tốn pin hơn chút) |
| `CONFIG_ZMK_BLE_EXPERIMENTAL_CONN=y` | Cải thiện kết nối, nên bật nếu Windows 11 hay bị mất kết nối |
| `CONFIG_ZMK_STUDIO=y` | Cho phép sửa keymap bằng ZMK Studio, không cần build lại |
| `CONFIG_ZMK_DISPLAY=y` | Bật màn hình |
| `CONFIG_ZMK_RGB_UNDERGLOW=y` + `CONFIG_WS2812_STRIP=y` | Bật đèn RGB (chỉ khi bàn phím có LED) |
| `CONFIG_ZMK_POINTING=y` | Cho phép phím điều khiển chuột (`&mkp`, `&mmv`). Đang bật |
| `CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=1` | Độ trễ chống dội phím: số càng nhỏ phản hồi càng nhanh |

> ⚠️ Tên bàn phím khi dò Bluetooth đang được đặt trong `build.yaml` (`-DCONFIG_ZMK_KEYBOARD_NAME=\"Corne\"`). Muốn đổi tên thì sửa ở đó. Tên tối đa 16 ký tự.

---

## 4b. Tùy chỉnh màn hình OLED

Màn hình được điều khiển bởi module **nice_oled** ([mctechnology17/zmk-nice-oled](https://github.com/mctechnology17/zmk-nice-oled)). Module này được khai báo trong `config/west.yml` và bật trong `build.yaml` bằng chữ `nice_oled` ở dòng `shield`.

Bạn **không cần viết code**. Mọi tùy chỉnh đều là bật/tắt tùy chọn trong `config/corne.conf`. Ở cuối file đó đã có sẵn khối `### OLED (nice_oled)` với các dòng đang tắt (có `#` ở đầu). Muốn dùng dòng nào thì xoá dấu `#`, commit và push, rồi nạp firmware mới.

### Hai màn hình hiển thị khác nhau

| Màn hình | Đang hiển thị (mặc định) |
|----------|--------------------------|
| **Trái** (central, nửa kết nối với máy tính) | Pin, USB/Bluetooth + profile đang dùng, tên layer (BAS/LOW/RAI), tốc độ gõ (WPM) với **Bongo Cat**, biểu tượng phím Ctrl/Shift/Alt/Win đang giữ, trạng thái CapsLock |
| **Phải** (peripheral) | Pin + hoạt hình **con mèo** |

`config/corne.conf` áp dụng cho **cả hai nửa**. Tùy chọn của màn trái thì nửa phải bỏ qua, và ngược lại, nên bạn cứ ghi chung một file.

### Đổi hoạt hình màn hình PHẢI

Chỉ bật **một** hoạt hình. Hoạt hình mặc định là con mèo; muốn đổi thì tắt mèo và bật cái khác:

```ini
CONFIG_NICE_OLED_WIDGET_ANIMATION_PERIPHERAL_CAT=n
CONFIG_NICE_OLED_WIDGET_ANIMATION_PERIPHERAL_POKEMON=y
```

| Tùy chọn | Hiển thị |
|----------|----------|
| `..._ANIMATION_PERIPHERAL_CAT` | Con mèo (mặc định) |
| `..._ANIMATION_PERIPHERAL_POKEMON` | Pokémon |
| `..._ANIMATION_PERIPHERAL_SPACEMAN` | Phi hành gia |
| `..._ANIMATION_PERIPHERAL_GEM` | Viên đá quý |
| `..._ANIMATION_PERIPHERAL_HEAD` | Hoạt hình cái đầu |
| `CONFIG_NICE_OLED_WIDGET_ANIMATION_PERIPHERAL=n` + `CONFIG_NICE_OLED_WIDGET_STATIC_IMAGE_PERIPHERAL=y` | Ảnh tĩnh (ít tốn pin hơn hoạt hình) |
| `CONFIG_NICE_OLED_WIDGET_ANIMATION_PERIPHERAL_SMART_BATTERY=y` | Chỉ chạy hoạt hình khi đủ pin, để tiết kiệm pin |

(`...` = `CONFIG_NICE_OLED_WIDGET`)

### Đổi hiển thị tốc độ gõ (WPM) ở màn TRÁI

| Tùy chọn | Hiển thị |
|----------|----------|
| `CONFIG_NICE_OLED_WIDGET_WPM_BONGO_CAT=y` | Mèo Bongo gõ trống theo tốc độ gõ (mặc định) |
| `CONFIG_NICE_OLED_WIDGET_WPM_LUNA=y` | Chú chó Luna chạy theo tốc độ gõ (nhớ tắt Bongo Cat) |
| `CONFIG_NICE_OLED_WIDGET_WPM_NUMBER=y` | Hiện con số WPM |
| `CONFIG_NICE_OLED_WIDGET_WPM_SPEEDOMETER=y` | Đồng hồ tốc độ |
| `CONFIG_NICE_OLED_WIDGET_WPM_GRAPH=y` | Biểu đồ WPM |
| `CONFIG_NICE_OLED_WIDGET_WPM=n` | Tắt hẳn phần WPM |

### Biểu tượng phím Ctrl/Shift/Alt/Win (màn TRÁI)

Mặc định module dùng biểu tượng **kiểu macOS** (⌘ ⌥). Nếu dùng Windows thì nên đổi:

```ini
CONFIG_NICE_OLED_WIDGET_MODIFIERS_INDICATORS_FIXED_SYMBOL_MACOS=n
CONFIG_NICE_OLED_WIDGET_MODIFIERS_INDICATORS_FIXED_SYMBOL_WINDOWS=y
```

Muốn hiện chữ `C S A G` thay cho biểu tượng thì thêm:

```ini
CONFIG_NICE_OLED_WIDGET_MODIFIERS_INDICATORS_FIXED_SYMBOL=n
CONFIG_NICE_OLED_WIDGET_MODIFIERS_INDICATORS_FIXED_LETTER=y
```

Muốn tắt hẳn phần này: `CONFIG_NICE_OLED_WIDGET_MODIFIERS_INDICATORS=n`.

### Các tùy chọn khác

| Tùy chọn | Tác dụng |
|----------|----------|
| `CONFIG_NICE_OLED_WIDGET_INVERTED=y` | Đảo màu (nền sáng, chữ tối) |
| `CONFIG_NICE_OLED_WIDGET_PROFILE_BIG=y` | Số profile Bluetooth hiển thị to hơn |
| `CONFIG_NICE_OLED_WIDGET_LAYER=n` | Ẩn tên layer |
| `CONFIG_NICE_OLED_WIDGET_HID_INDICATORS=n` | Ẩn trạng thái CapsLock |
| `CONFIG_NICE_OLED_WIDGET_CENTRAL_SHOW_BATTERY_PERIPHERAL_AND_CENTRAL=y` | Màn trái hiện pin của **cả hai nửa** (thử nghiệm) |
| `CONFIG_NICE_OLED_SHOW_SLEEP_ART_ON_SLEEP=y` | Hiện ảnh khi bàn phím ngủ |
| `CONFIG_ZMK_DISPLAY_BLANK_ON_IDLE=y` | **Tắt màn hình khi không gõ** (tiết kiệm pin rất nhiều; mặc định OLED luôn sáng) |

### Tên layer trên màn hình

Màn trái hiển thị tên layer lấy từ dòng `display-name` trong `config/corne.keymap`. Muốn đổi thì sửa ở đó, ví dụ:

```c
lower_layer {
    display-name = "NUM";
```

Tên nên ngắn (3–4 ký tự) vì màn hình chỉ rộng 32 pixel.

### Lưu ý

- **Pin:** OLED sáng liên tục và hoạt hình làm hao pin nhanh hơn. Nếu pin tụt nhanh, bật `CONFIG_ZMK_DISPLAY_BLANK_ON_IDLE=y` hoặc dùng ảnh tĩnh cho màn phải.
- **Phiên bản module:** `config/west.yml` đang ghim module nice_oled ở một phiên bản cụ thể (dòng `revision:`). Danh sách tùy chọn ở trên đúng cho phiên bản đó. Nếu đổi `revision` sang bản mới hơn, tên tùy chọn có thể khác; xem lại [README của module](https://github.com/mctechnology17/zmk-nice-oled).
- **Muốn dùng ảnh của riêng bạn** (logo, hoạt hình tự vẽ) thì phải fork module, chuyển ảnh sang mã C 1-bit bằng [LVGL Image Converter](https://lvgl.io/tools/imageconverter) rồi sửa code trong thư mục `assets/`. Đây là phần nâng cao, cần biết lập trình C cơ bản.
- **Build lỗi sau khi bật tùy chọn?** Thường là gõ sai tên. Tên phải viết HOA, không có dấu cách quanh dấu `=`.

---

## 5. File `build.yaml`

`build.yaml` đã được rút gọn cho đúng phần cứng của bạn (**nice!nano v2 + OLED 128x32**). Nó chỉ build 3 file:

```yaml
include:
  - board: nice_nano_v2
    shield: corne_left nice_oled
    cmake-args: -DCONFIG_ZMK_KEYBOARD_NAME=\"Corne\"
    artifact-name: corne_left_oled
    snippet: studio-rpc-usb-uart
  - board: nice_nano_v2
    shield: corne_right nice_oled
    artifact-name: corne_right_oled
  - board: nice_nano_v2
    shield: settings_reset
    artifact-name: settings_reset
```

Giải thích:
- `board`: loại chip. Của bạn là `nice_nano_v2`.
- `shield`: loại bàn phím + màn hình. `nice_oled` là màn OLED nhỏ; nếu đổi sang nice!view thì dùng `nice_view_adapter nice_epaper`; nếu không có màn hình thì chỉ ghi `corne_left`.
- **Đổi tên Bluetooth:** sửa chữ `Corne` trong dòng `cmake-args`, tối đa 16 ký tự.
- **Bàn phím có đèn LED RGB?** Thêm `rgb-config` vào snippet của **cả hai nửa**, ví dụ `snippet: rgb-config studio-rpc-usb-uart` cho nửa trái và `snippet: rgb-config` cho nửa phải.
- `artifact-name`: tên file `.uf2` khi build ra.
- `snippet: studio-rpc-usb-uart`: cho phép ZMK Studio kết nối qua USB (chỉ cần ở nửa trái).
- **Thụt lề rất quan trọng** trong file YAML. Dùng dấu cách, không dùng Tab.

---

## 6. Sửa keymap không cần code: ZMK Studio

Firmware này đã bật ZMK Studio, nên bạn có thể đổi phím bằng giao diện kéo thả:

1. Cắm nửa **trái** vào máy bằng USB.
2. Mở https://zmk.studio bằng Chrome hoặc Edge, rồi bấm **Connect**.
3. Bấm tổ hợp `&studio_unlock` để mở khoá. Trong keymap hiện tại, đó là giữ **RSE** rồi nhấn phím ngón cái **LWR**.
4. Đổi phím và bấm **Save**. Thay đổi có hiệu lực ngay, không cần build lại.

> Lưu ý: thay đổi trong Studio được lưu **trong bàn phím**, không cập nhật vào file `corne.keymap` trên GitHub. Nếu sau đó bạn nạp lại firmware mà không chạy `settings_reset`, các thay đổi trong Studio vẫn còn.

---

## 7. Quy trình làm việc hằng ngày

1. Sửa `config/corne.keymap` hoặc `config/corne.conf` (bằng VS Code, hoặc sửa thẳng trên web GitHub bằng nút ✏️).
2. Commit và push.
3. Vào tab **Actions** trên GitHub và chờ ✅.
   - Nếu thấy ❌: bấm vào job bị đỏ và kéo xuống tìm dòng có chữ `error`. Lỗi hay gặp nhất là **thiếu hoặc thừa phím** trong một layer, hoặc **gõ sai tên phím**.
4. Tải **Artifacts → firmware.zip** và giải nén.
5. Nạp file `.uf2`: bấm reset 2 lần, rồi kéo thả file vào ổ đĩa vừa hiện ra.

## 8. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|------------|------------|
| Build đỏ, báo `syntax error` | Thiếu dấu `;`, `>` hoặc `}`. So sánh lại với khối layer gốc |
| Build đỏ, báo `undeclared` | Gõ sai tên phím. Tra lại ở https://zmk.dev/docs/codes |
| Nửa phải không gõ được | Chạy `settings_reset` cho cả hai nửa, nạp lại firmware, rồi reset cả hai cùng lúc |
| Máy tính không thấy Bluetooth | Vào layer LOW, bấm `BTCLR`, rồi xoá thiết bị trên máy tính và ghép nối lại |
| Màn hình không sáng | Kiểm tra lại file đã nạp (`corne_left_oled` / `corne_right_oled`), chân hàn màn OLED, và trong `config/corne.conf` phải có `CONFIG_ZMK_DISPLAY=y` |

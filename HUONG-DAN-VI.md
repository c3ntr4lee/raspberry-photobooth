# Hướng dẫn lắp và chạy photobooth Raspberry Pi (tiếng Việt)

Bản gốc của [cupidbity/raspberry-photobooth](https://github.com/cupidbity/raspberry-photobooth) (MIT). File này chỉ thêm hướng dẫn tiếng Việt, code giữ nguyên.

Cách hoạt động: màn hình chờ → chạm màn hình hoặc bấm nút → đếm 3 giây → chụp → in ra giấy nhiệt → quay lại màn hình chờ. Ảnh luôn được lưu ở `~/photobooth/captures/`, kể cả khi không có máy in.

> Không có Raspberry Pi mà chỉ cần chụp bằng điện thoại/laptop thì dùng bản web: https://c3ntr4lee.github.io/cay-thong-qr/photobooth.html

---

## 1. Đồ cần mua

| Món | Ghi chú |
|---|---|
| Raspberry Pi 5 (4GB là đủ) | Pi 4 cũng chạy, nhưng cáp camera khác (xem mục 3) |
| Nguồn USB-C 5V/5A chính hãng cho Pi 5 | Đừng dùng sạc điện thoại, Pi sẽ báo thiếu điện |
| Thẻ microSD 32GB trở lên | Loại A1/A2 |
| Camera cho Pi | OV5647 (Camera v1) như bản gốc, hoặc Camera Module 3 nét hơn |
| **Cáp camera 22 chân ↔ 15 chân** cho Pi 5 | Pi 5 có khe camera nhỏ 22 chân, cáp đi kèm camera thường là 15 chân, không cắm vừa |
| Màn hình cảm ứng DSI 5" 800×480 | Bản gốc dùng Freenove. Pi 5 cũng cần cáp DSI 22 chân |
| Máy in nhiệt mini CSN-A4L (cổng USB) + giấy in 58mm | Không bắt buộc |
| Nguồn 5V/2A riêng cho máy in | Máy in kéo dòng đến 1,5A khi in, để riêng cho đơn giản |
| Nút arcade 24mm có đèn + vài dây cắm (jumper cái) | Không bắt buộc, chạm màn hình cũng chụp được |

Mua ở các shop linh kiện điện tử hoặc Shopee: tìm "Raspberry Pi 5", "Pi 5 camera cable 22pin", "máy in nhiệt mini CSN-A4L", "nút arcade 24mm".

Bản gốc chạy bằng pin 12V + mạch hạ áp 5V để mang đi được. Lần đầu nên dùng nguồn cắm tường như bảng trên, ít rủi ro hơn. Phần pin xem [hardware.md](hardware.md).

---

## 2. Cài hệ điều hành

1. Trên máy tính, tải **Raspberry Pi Imager** (raspberrypi.com/software).
2. Chọn thiết bị Raspberry Pi 5, hệ điều hành **Raspberry Pi OS (64-bit)** (bản có giao diện, không phải Lite), chọn thẻ nhớ.
3. Bấm **Edit settings**: đặt tên đăng nhập + mật khẩu, nhập Wi-Fi, tab Services bật **SSH**.
4. Ghi thẻ, cắm vào Pi, cắm nguồn. Đợi 1–2 phút cho Pi khởi động.

Từ máy tính, mở PowerShell và đăng nhập (thay `ten` bằng tên đăng nhập đã đặt):

```
ssh ten@raspberrypi.local
```

Mọi lệnh bên dưới gõ trong cửa sổ SSH này (hoặc Terminal ngay trên Pi).

---

## 3. Lắp và thử camera

**Tắt nguồn Pi trước khi cắm cáp camera.**

- Mở lẫy nhựa trên khe CAM/DISP, cắm cáp với **mặt tiếp điểm kim loại quay về phía bo mạch** đúng như in trên Pi, đóng lẫy lại.
- Pi 5 có 2 khe CAM/DISP 0 và 1, khe nào cũng được.

Bật Pi lên rồi thử:

```bash
rpicam-hello --list-cameras
rpicam-still -o thu.jpg
```

- Lệnh đầu phải liệt kê được camera (ví dụ `ov5647` hoặc `imx708`).
- Nếu báo `No cameras available`: tắt nguồn, kiểm tra lại chiều cáp và lẫy.
- Có màn hình thì `rpicam-hello -t 5000` hiện hình xem trước 5 giây.

---

## 4. Cài phần mềm

```bash
sudo apt update
sudo apt install -y python3-picamera2 python3-pil python3-pip python3-venv git rpicam-apps

cd ~
git clone https://github.com/c3ntr4lee/raspberry-photobooth photobooth
cd photobooth
python3 -m venv venv --system-site-packages
source venv/bin/activate
pip install -r requirements.txt
```

Thư mục **phải tên là `photobooth`** nằm ngay trong thư mục nhà (`~/photobooth`), vì code tìm hình nền và font ở `~/photobooth/assets`.

Kiểm tra file `/boot/firmware/config.txt` có các dòng sau (thường đã có sẵn):

```
camera_auto_detect=1
display_auto_detect=1
dtoverlay=vc4-kms-v3d
```

Sửa bằng `sudo nano /boot/firmware/config.txt`, Ctrl+O lưu, Ctrl+X thoát, rồi `sudo reboot`.

---

## 5. Máy in nhiệt (không bắt buộc)

- Cắm nguồn 5V riêng cho máy in, nạp giấy, cắm dây USB máy in vào Pi.
- Kiểm tra: `ls /dev/usb/lp*` phải thấy `/dev/usb/lp0`.
- In thử: `echo "xin chao" | sudo tee /dev/usb/lp0`
- Ảnh in ra nhạt quá hoặc đậm quá: xem mục "Print quality" trong [README.md](README.md).

---

## 6. Đấu nút bấm (không bắt buộc)

Nhìn chân GPIO của Pi, chân số 1 ở góc gần khe thẻ nhớ (có in ô vuông).

| Dây từ nút | Cắm vào chân Pi |
|---|---|
| Công tắc, chân 1 | **Pin 11** (GPIO 17) |
| Công tắc, chân 2 | **Pin 9** (GND) |
| Đèn LED + | Pin 2 (5V) |
| Đèn LED − | Pin 14 (GND) |

Công tắc không phân cực, cắm đảo cũng được. Đèn LED thì có cực: nếu không sáng, đảo 2 dây đèn.

---

## 7. Chạy

```bash
sudo -E XDG_RUNTIME_DIR=/run/user/$(id -u) WAYLAND_DISPLAY=wayland-0 SDL_VIDEODRIVER=wayland ~/photobooth/venv/bin/python ~/photobooth/photobooth.py
```

Tạo lệnh tắt cho lần sau chỉ cần gõ `photobooth`:

```bash
echo 'alias photobooth="sudo -E XDG_RUNTIME_DIR=/run/user/\$(id -u) WAYLAND_DISPLAY=wayland-0 SDL_VIDEODRIVER=wayland ~/photobooth/venv/bin/python ~/photobooth/photobooth.py"' >> ~/.bashrc
source ~/.bashrc
```

Lệnh phải chạy **khi màn hình của Pi đã vào giao diện desktop** (đăng nhập tự động, mặc định của Raspberry Pi OS).

Thoát: phím `Esc` hoặc `Q` trên bàn phím cắm vào Pi, hoặc `Ctrl+C` trong cửa sổ SSH.

Lấy ảnh về máy tính (gõ trong PowerShell trên máy tính):

```
scp -r ten@raspberrypi.local:~/photobooth/captures .
```

---

## 8. Đổi giao diện, thời gian đếm

Sửa các hằng số ở đầu `photobooth.py` (`nano ~/photobooth/photobooth.py`):

- `COUNTDOWN_SECONDS = 3`: số giây đếm ngược
- `SCREEN_W, SCREEN_H = 800, 480`: độ phân giải màn hình, đổi nếu màn hình khác 800×480
- `BUTTON_PIN = 17`: chân GPIO của nút
- Hình màn hình chờ: thay `assets/screen.png` bằng ảnh 800×480 của bạn (giữ ô vuông 480×480 ở giữa trống, đó là chỗ hiện camera)

---

## 9. Lỗi hay gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `No cameras available` | Tắt nguồn, cắm lại cáp đúng chiều. Pi 5 cần cáp 22 chân |
| `Device or resource busy` khi chạy | Đang có chương trình khác dùng camera (ví dụ `rpicam-hello`). Tắt nó đi |
| Lỗi `wayland` / màn hình đen | Pi chưa vào desktop, hoặc chạy qua SSH khi chưa ai đăng nhập. Để Pi tự đăng nhập vào desktop rồi chạy lại |
| Ảnh chụp được nhưng không in, log báo `Print error` | Máy in chưa có điện/giấy, hoặc không thấy `/dev/usb/lp0` |
| Pi tự khởi động lại khi in | Thiếu điện: tách nguồn máy in khỏi Pi |
| Bấm nút không ăn | Kiểm tra lại pin 11 và pin 9 (đếm từ chân số 1) |
| Biểu tượng tia sét / báo undervoltage | Dùng nguồn 5V/5A chính hãng cho Pi 5 |

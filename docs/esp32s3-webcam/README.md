# ESP32-S3 USB Webcam / Camera Projects

> รวบรวมโปรเจคกล้อง/เว็บแคมบน ESP32-S3 ทั้งแบบ USB UVC (กล้อง USB จริง) และแบบ Wi-Fi Streaming

---

## โปรเจคที่ 1: ESP32-S3 USB Webcam (UVC — กล้อง USB จริง)

**แหล่งที่มา:** [github.com/14790897/usb_webcam_esp32s3](https://github.com/14790897/usb_webcam_esp32s3)

โปรเจคนี้แปลง ESP32-S3 ให้เป็น **USB Video Class (UVC)** อุปกรณ์ เชื่อมต่อผ่านสาย USB-C แล้วคอมพิวเตอร์จะมองเห็นเป็น `/dev/video0` (Linux) หรือกล้อง USB มาตรฐาน (Windows/macOS) ไม่ต้องใช้ Wi-Fi

### หลักการทำงาน
- ESP32-S3 มี **USB OTG** ในตัว (GPIO 19/20) → สามารถทำตัวเป็น USB Device ได้
- ใช้กล้อง OV2640 / OV3660 → capture MJPEG frames
- ส่งผ่าน **UVC descriptor** → อุปกรณ์อ่านเป็น webcam มาตรฐาน

### ฟีเจอร์
- ✅ USB UVC มาตรฐาน — ใช้กับ Zoom, Teams, OBS ได้ทันที
- ✅ MJPEG streaming
- ✅ หลายความละเอียด (640×480, 800×600, 1280×720)
- ✅ ไม่ต้องติดตั้ง driver
- ✅ PTP (Plug and Play)

### วิธีใช้งาน (Probuilt Firmware)

1. ดาวน์โหลด `firmware.bin` จาก repo
2. ไปที่ [ESP Online Flash Tool](https://espressif.github.io/esptool-js/)
3. กด **Connect** → เลือก ESP32-S3 port
4. Add `firmware.bin` → Address `0x0`
5. กด **Program**

### วิธี Build ด้วย ESP-IDF

```bash
# ต้องใช้ ESP-IDF v5.0
git clone --recursive https://github.com/espressif/esp-idf.git
cd esp-idf && git checkout v5.0
./install.sh && . ./export.sh

# โคลน webcam project
git clone https://github.com/14790897/usb_webcam_esp32s3.git
cd usb_webcam_esp32s3

idf.py set-target esp32s3
idf.py menuconfig     # configure camera pins
idf.py build
idf.py -p /dev/ttyACM0 flash
```

---

## โปรเจคที่ 2: ESP32-S3 USB Webcam ด้วย PlatformIO

**แหล่งที่มา:** [JacobFV/esp32-usb-webcam](https://github.com/JacobFV/esp32-usb-webcam) และ [gist.github.com/JacobFV](https://gist.github.com/JacobFV/f36f57def2b0b1446036fef3fa4c1016)

โปรเจคนี้ใช้ **PlatformIO + ESP-IDF** เพื่อสร้าง UVC webcam บน Seeed XIAO ESP32S3 Sense (มีกล้องในตัว)

### ความแตกต่างจากโปรเจค Wi-Fi Camera

| Feature | Wi-Fi Camera (CameraWebServer) | USB UVC Webcam |
|--------|--------------------------------|---------------|
| การเชื่อมต่อ | Wi-Fi AP / Station → HTTP stream | USB-C direct |
| Driver ที่ต้องใช้ | ไม่มี (HTTP) | ไม่มี (UVC standard) |
| Latency | ~50-200ms (network) | ~5-20ms (USB) |
| Application | ดูผ่าน browser | Zoom, Teams, OBS โดยตรง |
| ความซับซ้อน | ต้อง config Wi-Fi | Plug and Play |

### สิ่งสำคัญในการ build

- `platformio.ini` ต้องตั้งค่า `src_dir = main`
- ESP-IDF v6.9.0 ที่ติด pin (camera dependency issue)
- UVC component ต้องแก้ไข `CMakeLists.txt` เล็กน้อยเพื่อหลีกเลี่ง duplicate `usb_descriptors.c.o`
- XIAO pinout ต้อง allow GPIO สูงสุดถึง 48 ใน Kconfig

### ผลลัพธ์

หลัง Flash เสร็จ Linux จะ report:
```
Espressif ESP UVC Device
/dev/video0
```

OpenCV อ่านได้ที่ `640x480`

---

## โปรเจคที่ 3: Wi-Fi Camera Web Server (CameraWebServer)

**แหล่งที่มา:** [XIAO-003-Webcam-with-XIAO-ESP32S3-Sense](https://github.com/Tutorials-By-Robocraze/XIAO-003-Webcam-with-XIAO-ESP32S3-Sense)

โปรเจคนี้ใช้จุดแข็งของ ESP32-S3 ในการสร้าง **Wi-Fi Camera Server** ดูผ่าน browser ได้ทั่วโลก

### โค้ดตัวอย่าง

```cpp
#include "esp_camera.h"
#include <WiFi.h>

const char *ssid = "YOUR_WIFI_SSID";
const char *password = "YOUR_WIFI_PASSWORD";

void startCameraServer();

void setup() {
  Serial.begin(115200);

  camera_config_t config;
  config.ledc_channel = LEDC_CHANNEL_0;
  config.ledc_timer = LEDC_TIMER_0;
  config.pin_d0 = Y2_GPIO_NUM;      // D0
  config.pin_d1 = Y3_GPIO_NUM;      // D1
  config.pin_d2 = Y4_GPIO_NUM;      // D2
  config.pin_d3 = Y5_GPIO_NUM;      // D3
  config.pin_d4 = Y6_GPIO_NUM;      // D4
  config.pin_d5 = Y7_GPIO_NUM;      // D5
  config.pin_d6 = Y8_GPIO_NUM;      // D6
  config.pin_d7 = Y9_GPIO_NUM;      // D7
  config.pin_xclk = XCLK_GPIO_NUM;  // XCLK
  config.pin_pclk = PCLK_GPIO_NUM;  // PCLK
  config.pin_vsync = VSYNC_GPIO_NUM;
  config.pin_href = HREF_GPIO_NUM;
  config.pin_sccb_sda = SIOD_GPIO_NUM;  // SDA
  config.pin_sccb_scl = SIOC_GPIO_NUM;  // SCL
  config.pin_pwdn = PWDN_GPIO_NUM;
  config.pin_reset = RESET_GPIO_NUM;
  config.xclk_freq_hz = 20000000;      // 20 MHz
  config.frame_size = FRAMESIZE_UXGA;  // 1600x1200
  config.pixel_format = PIXFORMAT_JPEG;
  config.grab_mode = CAMERA_GRAB_WHEN_EMPTY;
  config.fb_location = CAMERA_FB_IN_PSRAM;
  config.jpeg_quality = 12;          // 0-63 (ต่ำ = คุณภาพดี)
  config.fb_count = 1;

  // ถ้ามี PSRAM (ESP32-S3 N16R8 มี 8MB)
  if (psramFound()) {
    config.jpeg_quality = 10;
    config.fb_count = 2;             // Double buffer → smoother
    config.grab_mode = CAMERA_GRAB_LATEST;
    config.frame_size = FRAMESIZE_UXGA;
  } else {
    config.frame_size = FRAMESIZE_SVGA; // 800x600
    config.fb_count = 1;
  }

  // Initialize camera
  esp_err_t err = esp_camera_init(&config);
  if (err != ESP_OK) {
    Serial.printf("Camera init failed: 0x%x\n", err);
    return;
  }

  // Connect Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected!");
  Serial.print("Camera Stream: http://");
  Serial.print(WiFi.localIP());
  Serial.println(":81/stream");
  
  startCameraServer();
}

void loop() { delay(10000); }
```

### การใช้งาน

1. Flash โค้ดลง ESP32-S3
2. เปิด Serial Monitor ดู IP Address
3. เปิด Browser → เข้า `http://<ESP_IP>:80`
4. จะเห็น web interface พร้อม live stream

---

## ตารางเปรียบเทียบ 3 Approaches

| | USB UVC (Project 1 & 2) | Wi-Fi Camera Server (Project 3) | USB UAC + WebSocket |
|---|---|---|---|
| **เชื่อมต่อ** | USB-C direct | Wi-Fi | USB + WebSocket |
| **Latency** | 5-20ms | 50-200ms | ~20-50ms |
| **Software** | Zoom, Teams, OBS | Browser | Custom app |
| **Setup** | Plug & Play | Config Wi-Fi | Config + Custom app |
| **Range** | สาย USB (1-2m) | Wi-Fi range | สาย USB + network |
| **ความยาก** | Medium (ESP-IDF) | Low (Arduino) | High |

---

## อุปกรณ์ที่แนะนำ

- **Seeed XIAO ESP32S3 Sense** — มีกล้อง + mic + PSRAM ในตัว
- **ESP32-S3-DevKitC-1 + OV2640 module** — สำหรับโปรเจคแยกชิ้น
- **ESP32-S3-EYE** — บอร์ดที่มีกล้องในตัวจาก Espressif

## วิดีโอสาธิต

- [ESP32-S3 USB Camera & Audio WebSocket Test](https://www.youtube.com/watch?v=Hi-6Y12Jhgs){:target="_blank"}
- [DIY Heat Vision Camera Using ESP32 & MLX90640](https://www.youtube.com/watch?v=yBuEyAyZwvU){:target="_blank"}
- [ESP32-S3 CAM Live Video Streaming to Laptop via Ethernet](https://www.youtube.com/watch?v=j8Bdmp5PMSg){:target="_blank"}

## อ้างอิง
- [usb_webcam_esp32s3 by 14790897](https://github.com/14790897/usb_webcam_esp32s3)
- [XIAO ESP32S3 Sense Webcam Tutorial](https://github.com/Tutorials-By-Robocraze/XIAO-003-Webcam-with-XIAO-ESP32S3-Sense)
- [JacobFV/esp32-usb-webcam](https://github.com/JacobFV/esp32-usb-webcam)
- [ESP-IDF USB Device UVC Component](https://components.espressif.com/components/espressif/usb_device_uvc)

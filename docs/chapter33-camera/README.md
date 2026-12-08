# บทที่ 33: ESP32-S3 Camera

## บทนำและหลักการทำงาน

ESP32-S3 มี Camera Interface (CSI) ในตัว รองรับกล้อง OV2640, OV3660, OV5640 ผ่าน GPIO เฉพาะ สามารถทำ:
- จับภาพ/บันทึกลง SD Card
- สตรีมวิดีโอผ่าน Web Server (MJPEG)
- ตรวจจับการเคลื่อนไหว (Motion Detection)
- Face Detection/Recognition (กับ ESP-WHO)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1 + Camera Module (OV2640) **หรือ** ESP32-S3-EYE / ESP32-S3-CAM
- MicroSD Card (สำหรับเก็บภาพ)
- สายไฟ Jumper

## การเชื่อมต่อ (OV2640 กับ ESP32-S3-DevKitC-1)

| Camera Pin | ESP32-S3 GPIO |
|-----------|---------------|
| VCC | 3.3V |
| GND | GND |
| SCL (SCCB) | GPIO 18 |
| SDA (SCCB) | GPIO 17 |
| VSYNC | GPIO 38 |
| HREF | GPIO 37 |
| PCLK | GPIO 36 |
| XCLK | GPIO 39 |
| D0-D7 | GPIO 40-47 |

> **หมายเหตุ**: GPIO อาจแตกต่างตามบอร์ด ให้ดู datasheet บอร์ดที่ใช้

## Library และ Framework

- **Arduino**: ใช้ `esp32-camera` library (built-in ESP32 Arduino Core)
- **ESP-IDF**: ใช้ `esp_camera` component + ESP-WHO สำหรับ Face Detection

## โค้ดตัวอย่าง: Web Camera Server (Arduino)

```cpp
#include "esp_camera.h"
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

WebServer server(80);

// Camera config for OV2640
camera_config_t config;
config.ledc_channel = LEDC_CHANNEL_0;
config.ledc_timer = LEDC_TIMER_0;
config.pin_d0 = 40; config.pin_d1 = 41; config.pin_d2 = 42; config.pin_d3 = 43;
config.pin_d4 = 42; config.pin_d5 = 43; config.pin_d6 = 44; config.pin_d7 = 45;
config.pin_xclk = 39; config.pin_pclk = 36; config.pin_vsync = 38;
config.pin_href = 37; config.pin_sccb_sda = 17; config.pin_sccb_scl = 18;
config.pin_pwdn = -1; config.pin_reset = -1;
config.xclk_freq_hz = 20000000;
config.frame_size = FRAMESIZE_VGA;  // 640x480
config.pixel_format = PIXFORMAT_JPEG;
config.jpeg_quality = 12; config.fb_count = 2;

void handleStream() {
  WiFiClient client = server.client();
  String header = "HTTP/1.1 200 OK\r\nContent-Type: multipart/x-mixed-replace; boundary=frame\r\n\r\n";
  client.print(header);
  
  while (client.connected()) {
    camera_fb_t *fb = esp_camera_fb_get();
    if (!fb) continue;
    
    client.print("--frame\r\n");
    client.print("Content-Type: image/jpeg\r\n");
    client.print("Content-Length: " + String(fb->len) + "\r\n\r\n");
    client.write(fb->buf, fb->len);
    client.print("\r\n");
    esp_camera_fb_return(fb);
    
    if (!client.connected()) break;
  }
}

void setup() {
  Serial.begin(115200);
  esp_camera_init(&config);
  
  WiFi.begin("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD");
  while (WiFi.status() != WL_CONNECTED) delay(500);
  
  server.on("/stream", handleStream);
  server.begin();
  Serial.println("Camera Server: " + WiFi.localIP().toString());
}

void loop() {
  server.handleClient();
}
```

## Workshop

1. ติดตั้งกล้อง ทดสอบ Web Stream ที่ `http://<IP>/stream`
2. บันทึกภาพลง SD Card ทุก 10 วินาที
3. Motion Detection: จับภาพเมื่อตรวจจับการเคลื่อนไหว
4. Face Detection: ใช้ ESP-WHO (ต้องใช้ ESP-IDF)
5. ส่งภาพไป Telegram/Email เมื่อตรวจจับการเคลื่อนไหว

## อ้างอิง
- [Newbiely ESP32-S3 Camera](https://newbiely.com/tutorials/esp32-s3/esp32-s3-camera)
- [ESP32 Camera Library](https://github.com/espressif/esp32-camera)
- [ESP-WHO Face Detection](https://github.com/espressif/esp-who)

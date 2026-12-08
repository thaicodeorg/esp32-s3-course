# หลักสูตรเรียนรู้ ESP32-S3

> หลักสูตรอ้างอิง (Reference / Cookbook) สำหรับการเริ่มต้นใช้งาน ESP32-S3 (ESP32-S3-DevKitC-1 / N16R8) ด้วย Arduino IDE
> เนื้อหาแต่ละบทประกอบด้วย หลักการทำงาน, การต่อวงจร, โค้ดตัวอย่าง, และ Workshop ให้ฝึกปฏิบัติ

---

## 📋 เอกสารทางการจากผู้ผลิต (Official)

สำหรับข้อมูลที่ถูกต้องตามมาตรฐานจาก Espressif Systems โดยตรง:

- [🏭 ESP32-S3-DevKitC-1 v1.0 — คู่มือผู้ใช้ (ฉบับแปลภาษาไทย)](./espressif/README.md)
  - Block Diagram, Pin Layout, Ordering Information, Component Description
  - แปลจากเอกสารทางการ: [docs.espressif.com](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.0.html)

---

## 🎬 วิดีโอแนะนำจาก YouTube

รวมลิงก์วิดีโอสอน ESP32-S3 จาก YouTube (เปิดดูในแท็บใหม่):

- [🎥 ดูรายการวิดีโอทั้งหมด](./youtube/index.html)

---

## 📷 โปรเจคกล้อง / Webcam

สร้างกล้อง USB หรือ Wi-Fi Camera ด้วย ESP32-S3:

- [📷 ESP32-S3 USB Webcam & Camera Projects](./esp32s3-webcam/README.md)
  - USB UVC Webcam (Plug & Play กับ Zoom/Teams/OBS)
  - CameraWebServer (Wi-Fi Streaming ผ่าน Browser)
  - platformio.ini อธิบายละเอียดทุกบรรทัด

---

## 🔧 หลักสูตร PlatformIO (VS Code)

สำหรับผู้ที่ต้องการใช้ PlatformIO บน VS Code แทน Arduino IDE:

### พื้นฐาน PlatformIO
- [บทที่ 1: รู้จัก PlatformIO](./platformio/chapter01-platformio-intro/README.md)
- [บทที่ 2: ติดตั้ง VS Code และ PlatformIO Extension](./platformio/chapter02-vscode-setup/README.md)
- [บทที่ 3: สร้างโปรเจคใหม่กับ ESP32-S3](./platformio/chapter03-new-project/README.md)

### การตั้งค่าและ Build
- [บทที่ 4: การตั้งค่า Board และ platformio.ini](./platformio/chapter04-board-config/README.md)
- [บทที่ 5: ตั้งค่า Flash และ PSRAM สำหรับ N16R8](./platformio/chapter05-flash-psram/README.md)
- [บทที่ 6: Upload, Monitor และแก้ไขปัญหาเบื้องต้น](./platformio/chapter06-upload-monitor/README.md)

### Library และ Debug
- [บทที่ 7: การจัดการ Library ใน PlatformIO](./platformio/chapter07-library-management/README.md)
- [บทที่ 8: JTAG Debug บน ESP32-S3](./platformio/chapter08-jtag-debug/README.md)

### Framework ขั้นสูง
- [บทที่ 9: ใช้ ESP-IDF Framework กับ PlatformIO](./platformio/chapter09-espidf-framework/README.md)
- [บทที่ 10: platformio.ini ขั้นสูง และสรุป PlatformIO](./platformio/chapter10-ini-advanced/README.md)

---

## 📚 สารบัญหลักสูตร (Community / Arduino IDE)

### พื้นฐานบอร์ด
- [บทที่ 1: รู้จัก ESP32-S3 N16R8](./chapter01-esp32-s3-intro/README.md)
- [บทที่ 2: ESP32-S3 Pinout Reference](./chapter02-pinout-reference/README.md)
- [บทที่ 3: เริ่มต้นใช้งาน ESP32-S3 กับ Arduino IDE](./chapter03-getting-started/README.md)

### GPIO พื้นฐาน
- [บทที่ 6: Button ควบคุม LED](./chapter06-button-controlled-led/README.md)
- [บทที่ 7: Servo Motor](./chapter07-servo-motor/README.md)

### เซ็นเซอร์และ RFID
- [บทที่ 8: RFID RC522](./chapter08-rfid/README.md)
- [บทที่ 9: RGB LED (มือต่อ)](./chapter09-rgb-led/README.md)
- [บทที่ 10: IR Sensor](./chapter10-ir-sensor/README.md)
- [บทที่ 11: LDR (แสง)](./chapter11-ldr-sensor/README.md)
- [บทที่ 12: Joystick Module](./chapter12-joystick/README.md)
- [บทที่ 13: Ultrasonic Sensor (HC-SR04)](./chapter13-ultrasonic/README.md)
- [บทที่ 14: MQ2 Gas Sensor](./chapter14-mq2-sensor/README.md)

### อุปกรณ์อินพุตและการแสดงผล
- [บทที่ 15: 4x4 Keypad](./chapter15-4x4-keypad/README.md)
- [บทที่ 16: Rotary Encoder](./chapter16-rotary-encoder/README.md)
- [บทที่ 17: OLED Display (SSD1306)](./chapter17-oled-display/README.md)
- [บทที่ 18: Buzzer](./chapter18-buzzer/README.md)
- [บทที่ 19: RGB LED Module (KY-016)](./chapter19-rgb-led-module/README.md)
- [บทที่ 20: LED Matrix 8x8 (MAX7219)](./chapter20-led-matrix/README.md)
- [บทที่ 21: 7-Segment Display 1 Digit](./chapter21-7segment-1digit/README.md)

### เซ็นเซอร์สภาพแวดล้อมและขั้นสูง
- [บทที่ 22: PIR Motion Sensor](./chapter22-pir-motion/README.md)
- [บทที่ 23: Rain Drop Sensor](./chapter23-rain-drop/README.md)
- [บทที่ 24: Heart Rate Sensor](./chapter24-heart-rate/README.md)
- [บทที่ 25: Momentary Push Button](./chapter25-momentary-button/README.md)
- [บทที่ 26: WS2812 RGB LED Strip (Addressable LED)](./chapter26-ws2812-rgb/README.md)
- [บทที่ 27: Sound Detection Sensor (KY-037)](./chapter27-sound-detection/README.md)
- [บทที่ 28: Soil Moisture Sensor](./chapter28-soil-sensor/README.md)

### บทพิเศษ
- [บทที่ 5: 30832 Module](./chapter05-30832-2/README.md)

---

## ข้อแนะนำก่อนเรียน
- ควรมีพื้นฐานการเขียนโปรแกรมภาษา C/C++ เบื้องต้น
- ใช้บอร์ด **ESP32-S3-DevKitC-1 (N16R8)** หรือบอร์ด ESP32-S3 รูปแบบใกล้เคียงกัน
- ติดตั้ง Arduino IDE พร้อม Board Package สำหรับ ESP32

## อ้างอิง
- [Espressif ESP32-S3 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [Arduino-ESP32 Core GitHub](https://github.com/espressif/arduino-esp32)

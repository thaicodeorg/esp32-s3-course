# บทที่ 3: เริ่มต้นใช้งาน ESP32-S3 กับ Arduino IDE

## บทนำและหลักการทำงาน

ก่อนจะเริ่มเขียนโปรแกรมควบคุม ESP32-S3 ได้ เราต้องติดตั้ง Arduino IDE พร้อมด้วย Board Package สำหรับ ESP32 ก่อน ส่วนขยายนี้จะเพิ่ม template และ compiler ที่ใช้ compile โค้ด C++ ของเราให้เหมาะสมกับสถาปัตยกรรม Xtensa LX7

## อุปกรณ์ที่ใช้
- คอมพิวเตอร์ (Windows / macOS / Linux)
- Arduino IDE (แนะนำเวอร์ชัน 1.8.x หรือ 2.x)
- ESP32-S3-DevKitC-1 + สาย USB-C

## ขั้นตอนการติดตั้ง

### 1. ติดตั้ง Arduino IDE
ดาวน์โหลดจาก [arduino.cc](https://www.arduino.cc/en/software) แล้วติดตั้งตามปกติ

### 2. เพิ่ม Board URL สำหรับ ESP32
ไปที่ **File → Preferences** (Arduino IDE 1.8) หรือ **File → Preferences → Additional boards manager URLs**
- วาง URL นี้: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
- กด OK

### 3. ติดตั้ง ESP32 Board Package
ไปที่ **Tools → Board → Boards Manager…**
- ค้นหา "ESP32 by Espressif Systems"
- กด Install (แนะนำเวอร์ชันล่าสุด เช่น 3.0.x ขึ้นไป)

### 4. เลือกบอร์ด
ไปที่ **Tools → Board → ESP32 Arduino → ESP32S3 Dev Module**

### 5. เลือกพอร์ต USB — สิ่งที่มือใหม่มักงง

บอร์ด ESP32-S3-DevKitC-1 มีพอร์ต USB Type-C **2 ช่อง** บนบอร์ด ซึ่งมีวงจรภายในและหน้าที่ต่างกัน ต้องเลือกให้ถูกช่องตามลักษณะการใช้งาน:

---

#### 🔌 พอร์ตที่ 1: USB to UART (มักเขียนกำกับว่า `UART` หรือ `COM`)

พอร์ตนี้จะวิ่งผ่าน **ชิปแปลงสัญญาณ USB-to-Serial** บนบอร์ด (เช่น **CH343P** หรือ **CP2102**) ก่อนส่งเข้าขา `TX0` และ `RX0` ของ ESP32-S3

**หน้าที่หลัก:**
- **อัปโหลดโค้ด (Flash Firmware):** เป็นช่องมาตรฐานที่เสถียรที่สุดสำหรับการอัปโหลดโปรแกรม เพราะวงจรชิปแปลงจะช่วยสั่งรีเซ็ตและเข้าโหมด Bootloader ให้อัตโนมัติ
- **ดูข้อมูล Debug (`Serial Monitor`):** ใช้รับ-ส่งข้อความผ่าน `Serial.print()` โดยต้องตั้งค่า Baud Rate ให้ตรงกัน (เช่น `115200`)

**จุดเด่น:** พอร์ต COM ในคอมพิวเตอร์จะไม่หายไปเวลาบอร์ดรีเซ็ตตัวเอง ทำให้ไล่ดู Error ตั้งแต่ตอนบอร์ดเริ่มบูตได้ครบถ้วน

---

#### 🔌 พอร์ตที่ 2: ESP32-S3 (มักเขียนกำกับว่า `USB` หรือ `OTG`)

พอร์ตนี้จะ **ต่อตรงเข้าขา GPIO 19 (D-) และ GPIO 20 (D+)** ของชิป ESP32-S3 โดยไม่ผ่านชิปแปลงตัวกลาง (เรียกว่า **Native USB / USB-OTG**)

**หน้าที่หลัก:**
- **จำลองเป็นอุปกรณ์ USB (USB Device):** ทำให้บอร์ดทำตัวเป็น คีย์บอร์ด, เมาส์, จอยสติ๊ก (HID), แฟลชไดรฟ์ (MSC) หรืออุปกรณ์ MIDI เมื่อเสียบเข้าคอมพิวเตอร์
- **ควบคุมอุปกรณ์ USB อื่น (USB Host / OTG):** สามารถนำแฟลชไดรฟ์, กล้อง USB หรือคีย์บอร์ด มาเสียบเข้าที่พอร์ตนี้เพื่อให้ ESP32-S3 อ่านข้อมูลได้
- **อัปโหลดโค้ดและทำ JTAG Debugging:** ใช้อัปโหลดโค้ดด้วยความเร็วสูง (ไม่ต้องสนค่า Baud Rate) และทำ Hardware Debug แบบเจาะลึกได้โดยไม่ต้องซื้อตัวดีบักแยก

**ข้อสังเกต:** ทุกครั้งที่บอร์ดรีเซ็ต พอร์ตในคอมพิวเตอร์จะหลุดแล้วเชื่อมต่อใหม่ชั่วคราว

---

### 📋 สรุป: ควรเลือกเสียบช่องไหน?

| ลักษณะการใช้งาน | ช่องที่แนะนำ | การตั้งค่าใน Arduino IDE (`Tools`) |
|---|---|---|
| **เขียนโค้ดทั่วไป / ดู Serial Monitor แบบเสถียร** | **USB to UART** | `USB CDC On Boot` = **Disabled** |
| **ทำคีย์บอร์ด-เมาส์จำลอง / อ่านแฟลชไดรฟ์ / JTAG Debug** | **ESP32-S3 (Native USB)** | `USB CDC On Boot` = **Enabled** *(หากต้องการให้ `Serial.print()` ออกช่องนี้)* |

> **ทิปเพิ่มเติม:**
> - ทั้ง 2 ช่องสามารถใช้จ่ายไฟ 5V เลี้ยงบอร์ดได้เหมือนกัน
> - หากเสียบช่อง **ESP32-S3 (Native USB)** แล้วอัปโหลดโค้ดไม่เข้า ให้กดปุ่ม **BOOT** ค้างไว้ แล้วกด **RST** 1 ครั้ง จากนั้นปล่อยปุ่ม BOOT เพื่อบังคับเข้าโหมดอัปโหลด

---

### 6. เลือก Port ใน Arduino IDE
หลังจากเสียบสาย USB-C เข้าช่องที่ต้องการแล้ว:
- **Windows:** เลือก COM port ที่บอร์ดต่อ (COM3, COM4, COM5 ฯลฯ) — อาจต้องติดตั้ง driver **CH340/CH343/CP210x** ถ้า Windows ไม่เจอ
- **macOS:** เลือก `/dev/cu.usbserial-*` หรือ `/dev/cu.usbmodem-*`
- **Linux:** เลือก `/dev/ttyUSB0` หรือ `/dev/ttyACM0`

### 7. อัปโหลดสเก็ตช์ Blink
เขียนสเก็ตช์ตามตัวอย่างด้านล่าง แล้วกด Upload

## โค้ดตัวอย่าง: Blink

```cpp
// ตัวอย่าง Blink LED บนบอร์ด ESP32-S3
// Onboard LED ส่วนใหญ่อยู่ที่ GPIO 2 (อาจเปลี่ยนตามบอร์ด)

const int LED_PIN = 2;  // GPIO 2 สำหรับ onboard LED

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
  Serial.println("ESP32-S3 Blink Started!");
}

void loop() {
  digitalWrite(LED_PIN, HIGH);   // เปิดไฟ
  Serial.println("LED ON");
  delay(1000);                   // รอ 1 วินาที
  digitalWrite(LED_PIN, LOW);    // ปิดไฟ
  Serial.println("LED OFF");
  delay(1000);                   // รอ 1 วินาที
}
```

### ผลลัพธ์ที่คาดหวัง
- LED สีฟ้าบนบอร์ดกระพริบทุกๆ 1 วินาที
- Serial Monitor แสดงข้อความ "LED ON" / "LED OFF"

## การแก้ไขปัญหาเบื้องต้น

| อาการ | สาเหตุที่เป็นไปได้ | วิธีแก้ |
|--------|-------------------|---------|
| ไม่เจอ Port | Driver ไม่ครบ | ติดตั้ง driver ของชิป USB-to-Serial (CH340/CH343/CP210x) |
| Upload ไม่ผ่าน | พอร์ตผิดชนิด หรือ Native USB ไม่เข้า Boot mode | หากใช้ Native USB พอร์ต ต้องกด BOOT → RST จึงจะเข้า Download mode (ดูสรุปตารางข้างต้น) |
| Board ไม่ตอบสนอง | เลือกบอร์ดผิด | ตรวจสอบว่าเลือก "ESP32S3 Dev Module" |
| คอมไพล์ error | Library ไม่ครบ | ลบแล้วติดตั้ง ESP32 package ใหม่ |

## Workshop
1. ติดตั้ง Arduino IDE และ ESP32 package ให้เรียบร้อย
2. อัปโหลดสเก็ตช์ Blink แล้วให้ LED บนบอร์ดกระพริบ
3. แก้โค้ดให้กระพริบเร็วขึ้น (delay 200 ms) ช้าลง (delay 3000 ms)
4. เปลี่ยน `LED_PIN` เป็น GPIO 5 แล้วต่อ LED external (ผ่าน resistor 330Ω) ทดสอบว่าทำงานหรือไม่

## อ้างอิง
- [Espressif Arduino Core Docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [OceanLabz Getting Started](https://www.oceanlabz.in/getting-started-with-esp32-s3-devkit-n16r8-board/)

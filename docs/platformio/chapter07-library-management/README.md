# บทที่ 7: การจัดการ Library ใน PlatformIO

## บทนำและหลักการทำงาน

PlatformIO มีระบบ Library Registry ที่ช่วยติดตั้ง library แบบ semantic versioning ผ่าน `platformio.ini` เพียงระบุชื่อและเวอร์ชัน ระบบจะดาวน์โหลดและติดตั้งให้อัตโนมัติ เมื่อเพื่อนร่วมทีม clone โปรเจคก็จะได้ library เหมือนกันทันที

## อุปกรณ์ที่ใช้
- VS Code + PlatformIO Extension
- ESP32-S3-DevKitC-1

## วิธีติดตั้ง Library

### วิธีที่ 1: ระบุใน platformio.ini (แนะนำสำหรับทีมงาน)

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

lib_deps =
    ; รูปแบบที่ 1: owner/name @ version
    bblanchon/ArduinoJson @ ^6.21.0
    
    ; รูปแบบที่ 2: ID จาก PlatformIO Registry
    ; 13  ; ArduinoJson ID = 13
    
    ; รูปแบบที่ 3: GitHub repository
    ; https://github.com/me-no-dev/ESPAsyncWebServer.git
    
    ; รูปแบบที่ 4: local path
    ; ${PROJECT_DIR}/lib/my_lib
```

### วิธีที่ 2: ผ่าน PlatformIO Home (GUI)

1. เปิด **PlatformIO Home**
2. ไปที่แท็บ **Libraries**
3. ค้นหา library ที่ต้องการ เช่น "ArduinoJson"
4. กด **Add to Project**

## Library ที่มักใช้กับ ESP32-S3

```ini
lib_deps =
    ; Wi-Fi & Web
    bblanchon/ArduinoJson @ ^6.21.0          ; JSON parser
    me-no-dev/ESPAsyncWebServer @ ^1.2.3       ; Async Web Server
    
    ; Sensor
    adafruit/Adafruit Unified Sensor @ ^1.1.9
    adafruit/DHT sensor library @ ^1.4.4
    
    ; Display
    adafruit/Adafruit SSD1306 @ ^2.5.7         ; OLED
    adafruit/Adafruit GFX Library @ ^1.11.9    ; Dependency
    
    ; Motor / Servo
    madhephaestus/ESP32Servo @ ^1.0.0
    
    ; Communication
    marcoschwartz/LiquidCrystal_I2C @ ^1.1.4
    
    ; NeoPixel / WS2812
    adafruit/Adafruit NeoPixel @ ^1.11.0
```

## การใช้ Library ในโค้ด

ตัวอย่าง ArduinoJson:

```cpp
#include <ArduinoJson.h>

void setup() {
  Serial.begin(115200);

  StaticJsonDocument<256> doc;
  doc["sensor"] = "DHT22";
  doc["temperature"] = 25.4;
  doc["humidity"] = 60;

  String output;
  serializeJson(doc, output);
  Serial.println(output);
  // ผลลัพธ์: {"sensor":"DHT22","temperature":25.4,"humidity":60}
}

void loop() { }
```

## การจัดการ Library ที่ติดตั้งแล้ว

```bash
# ดู library ที่ติดตั้งทั้งหมด
pio lib list

# อัปเดต library ทั้งหมด
pio lib update

# ลบ library ที่ไม่ใช้
pio lib uninstall bblanchon/ArduinoJson

# ค้นหา library
pio lib search "dht22"

# ข้อมูล library เฉพาะตัว
pio lib show "bblanchon/ArduinoJson"
```

## การใช้ Library จากโฟลเดอร์ lib/ (Local Library)

หากคุณมี library ส่วนตัว วางไว้ในโฟลเดอร์ `lib/` ของโปรเจค:

```
my-project/
├── platformio.ini
├── src/
│   └── main.cpp
├── lib/
│   └── MyCustomLib/
│       ├── MyCustomLib.h
│       └── MyCustomLib.cpp
```

ใน `main.cpp`:
```cpp
#include <MyCustomLib.h>
```

ไม่ต้องระบุใน `lib_deps` เพราะ PlatformIO จะหาใน `lib/` อัตโนมัติ

## Workshop
1. สร้างโปรเจคใหม่ เพิ่ม `lib_deps = bblanchon/ArduinoJson @ ^6.21.0`
2. Build โปรเจคแล้วตรวจสอบว่า PlatformIO ดาวน์โหลด library ให้หรือไม่ (ดูใน `.pio/libdeps/`)
3. เขียนโค้ด parse/serialize JSON ง่ายๆ แล้ว upload + monitor
4. ลองค้นหา library "DHT22" หรือ "NeoPixel" แล้วเพิ่มเข้าโปรเจค

## อ้างอิง
- [PlatformIO Library Manager](https://docs.platformio.org/en/latest/librarymanager/index.html)

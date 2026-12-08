# บทที่ 9: ใช้ ESP-IDF Framework กับ PlatformIO

## บทนำและหลักการทำงาน

นอกจาก **Arduino Framework** แล้ว PlatformIO ยังรองรับ **ESP-IDF (Espressif IoT Development Framework)** ซึ่งเป็นซอฟต์แวร์พัฒนาทางการจาก Espressif ให้ควบคุม ESP32-S3 ได้ลึกกว่า Arduino เหมาะสำหรับ:

- FreeRTOS task management
- Low-level peripheral control
- BLE/Wi-Fi configuration แบบละเอียด
- Power management
- Production-grade firmware

> หมายเหตุ: ESP-IDF ใช้ภาษา C (ไม่ใช่ C++ Arduino-style) และมี learning curve สูงกว่า Arduino framework

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1 (N16R8)
- VS Code + PlatformIO Extension

## การตั้งค่า platformio.ini สำหรับ ESP-IDF

```ini
[env:esp32-s3-idf]
platform = espressif32
board = esp32-s3-devkitc-1
framework = espidf          ; ← เปลี่ยนจน arduino เป็น espidf

board_build.arduino.memory_type = qio_opi
board_build.partitions = default_16MB.csv

monitor_speed = 115200
```

## โครงสร้างโปรเจค ESP-IDF

ESP-IDF ใช้โครงสร้างที่แตกต่างจาก Arduino:

```
my-idf-project/
├── platformio.ini
├── src/
│   └── main.c              ; ต้องเป็น .c ไม่ใช่ .cpp (ยกเว้นถ้าใช้ C++)
├── CMakeLists.txt          ; Build config สำหรับ ESP-IDF
└── sdkconfig               ; ESP-IDF configuration (สร้างอัตโนมัติ)
```

## โค้ดตัวอย่าง: Blink ด้วย ESP-IDF

ไฟล์ `src/main.c`:

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"

#define LED_GPIO GPIO_NUM_2

void app_main(void)
{
    // กำหนดค่า GPIO
    gpio_reset_pin(LED_GPIO);
    gpio_set_direction(LED_GPIO, GPIO_MODE_OUTPUT);

    while (1) {
        gpio_set_level(LED_GPIO, 1);
        printf("LED ON\n");
        vTaskDelay(1000 / portTICK_PERIOD_MS);

        gpio_set_level(LED_GPIO, 0);
        printf("LED OFF\n");
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

ไฟล์ `src/CMakeLists.txt`:
```cmake
idf_component_register(SRCS "main.c"
                       INCLUDE_DIRS ".")
```

## Arduino Framework vs ESP-IDF

| ฟีเจอร์ | Arduino Framework | ESP-IDF |
|---------|------------------|---------|
| ภาษา | C++ (Arduino API) | C / C++ (ESP-IDF API) |
| ความง่าย | ง่าย คล้าย Arduino Uno | ซับซ้อนกว่า |
| Library | เยอะมาก (Arduino ecosystem) | น้อยกว่า แต่ลึกกว่า |
| FreeRTOS | ซ่อนไว้หลัง Arduino API | ควบคุมเองได้เต็มที่ |
| การ debug | จำกัด (Arduino) | JTAG เต็มรูปแบบ |
| Wi-Fi/BLE | ง่าย แต่ลดลงได้น้อย | ควบคุมละเอียด |
| แนะนำสำหรับ | มือใหม่ / Prototype | Production / Advanced |

## การรวม Arduino + ESP-IDF (Arduino as ESP-IDF Component)

ESP-IDF รองรับการใช้ Arduino core เป็น component ย่อย:

```ini
[env:esp32-s3-idf-arduino]
platform = espressif32
board = esp32-s3-devkitc-1
framework = espidf

; เพิ่ม Arduino component
board_build.arduino.upstream_packages = yes
lib_deps =
    espressif/arduino-esp32 @ ^3.0.0
```

> หมายเหตุ: วิธีนี้ใช้งานยากกว่า framework = arduino เพียวๆ แนะนำของผู้มีประสบการณ์

## Workshop
1. สร้างโปรเจคใหม่ ตั้ง `framework = espidf` แล้ว build ดูว่า toolchain download อะไรเพิ่ม
2. เขียนโค้ด Blink ด้วย ESP-IDF API (`gpio_set_level`, `vTaskDelay`) แล้ว upload
3. เปิด Serial Monitor และตรวจสอบ output
4. (ขั้นสูง) ลองสร้าง Task 2 ตัวด้วย FreeRTOS ให้ Task หนึ่งกระพริบ LED Task สอง print ข้อความ

## อ้างอิง
- [PlatformIO ESP-IDF Framework](https://docs.platformio.org/en/latest/frameworks/espidf.html)
- [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/)

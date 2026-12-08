# บทที่ 34: Deep Sleep Mode กับ ESP32-S3

## บทนำและหลักการทำงาน

Deep Sleep เป็นโหมดประหยัดพลังงานสูงสุดของ ESP32-S3:
- CPU, Wi-Fi, Bluetooth หยุดทำงานหมด
- RTC Memory และ RTC Peripherals ยังทำงาน (เก็บข้อมูลได้)
- Wake up ได้จาก: Timer, GPIO (External), Touch, ULP, UART

การใช้พลังงาน:
- Active mode: ~80-100 mA
- Light Sleep: ~0.8-1 mA
- **Deep Sleep: ~5-10 µA** (RTC only)

## Wake-up Sources

| Wake Source | คำอธิบาย | ฟังก์ชัน |
|------------|----------|---------|
| Timer | นับเวลาตื่นเอง | `esp_sleep_enable_timer_wakeup()` |
| Ext0 | GPIO เดียว (RTC GPIO) | `esp_sleep_enable_ext0_wakeup()` |
| Ext1 | หลาย GPIO (RTC GPIO) | `esp_sleep_enable_ext1_wakeup()` |
| Touch | Touch Sensor | `esp_sleep_enable_touchpad_wakeup()` |
| ULP | Ultra Low Power Coprocessor | `esp_sleep_enable_ulp_wakeup()` |

## โค้ดตัวอย่าง: Timer Wake Up

```cpp
#include <Arduino.h>

#define uS_TO_S_FACTOR 1000000ULL
#define TIME_TO_SLEEP 30  // วินาที

RTC_DATA_ATTR int bootCount = 0;

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  bootCount++;
  Serial.printf("Boot count: %d\n", bootCount);
  Serial.println("Going to sleep now");
  
  esp_sleep_enable_timer_wakeup(TIME_TO_SLEEP * uS_TO_S_FACTOR);
  esp_deep_sleep_start();
}

void loop() {
  // ไม่มี loop เพราะจะ deep sleep ทันที
}
```

## ตัวอย่าง: GPIO Wake Up (External)

```cpp
#define WAKEUP_GPIO GPIO_NUM_33  // RTC GPIO เท่านั้น!

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  // ตรวจสอบสาเหตุการตื่น
  esp_sleep_wakeup_cause_t cause = esp_sleep_get_wakeup_cause();
  if (cause == ESP_SLEEP_WAKEUP_EXT0) {
    Serial.println("Woken by EXT0 (Button)");
  } else if (cause == ESP_SLEEP_WAKEUP_TIMER) {
    Serial.println("Woken by Timer");
  }
  
  pinMode(WAKEUP_GPIO, INPUT_PULLUP);
  
  // ตื่นเมื่อ GPIO LOW (กดปุ่ม)
  esp_sleep_enable_ext0_wakeup(WAKEUP_GPIO, 0);
  
  Serial.println("Going to sleep... Press button to wake");
  esp_deep_sleep_start();
}
```

## ตัวอย่าง: Multiple GPIO Wake Up (EXT1)

```cpp
#define BUTTON1_GPIO GPIO_NUM_33
#define BUTTON2_GPIO GPIO_NUM_34

void setup() {
  Serial.begin(115200);
  
  esp_sleep_wakeup_cause_t cause = esp_sleep_get_wakeup_cause();
  if (cause == ESP_SLEEP_WAKEUP_EXT1) {
    uint64_t wakeup_gpio = esp_sleep_get_ext1_wakeup_status();
    if (wakeup_gpio & (1ULL << BUTTON1_GPIO)) Serial.println("Button 1 pressed");
    if (wakeup_gpio & (1ULL << BUTTON2_GPIO)) Serial.println("Button 2 pressed");
  }
  
  // ตื่นเมื่อ GPIO ใดก็ตามเป็น HIGH
  esp_sleep_enable_ext1_wakeup(
    (1ULL << BUTTON1_GPIO) | (1ULL << BUTTON2_GPIO),
    ESP_EXT1_WAKEUP_ANY_HIGH
  );
  
  esp_deep_sleep_start();
}
```

## RTC DATA Attribute

```cpp
RTC_DATA_ATTR int bootCount = 0;  // คงค่าไว้ระหว่าง deep sleep
RTC_DATA_ATTR float lastTemp = 0;
RTC_DATA_ATTR char deviceName[20] = "ESP32-S3";
```

## Workshop

1. ทดสอบ Timer Wake Up ทุก 10 วินาที
2. กดปุ่ม Wake Up (EXT0) ใช้ GPIO 33
3. Multi-button Wake Up (EXT1) 2 ปุ่ม
4. Data Logger: อ่านเซ็นเซอร์ → เก็บ RTC → Deep Sleep 1 ชม. → ตื่นส่งข้อมูล
4. วัดกระแสไฟฟ้าจริงขณะ Deep Sleep

## อ้างอิง
- [ESP32-S3 Deep Sleep](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/sleep_modes.html)
- [Newbiely Deep Sleep](https://newbiely.com/tutorials/esp32-s3/esp32-s3-deep-sleep)

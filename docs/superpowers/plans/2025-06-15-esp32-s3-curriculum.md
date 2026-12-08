# ESP32-S3 Curriculum Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a 28-chapter Thai-language ESP32-S3 reference curriculum with downloadable images and Arduino IDE code examples.

**Architecture:** Each chapter is a self-contained Markdown document under `docs/chapter{NN}-{topic}/` with its own `assets/` folder for images. A root `docs/README.md` serves as the curriculum Table of Contents. Content is written in Thai with C++/Arduino code blocks.

**Tech Stack:** Markdown, Python (for image scraping), curl/wget.

**Spec:** `docs/superpowers/specs/2025-06-15-esp32-s3-curriculum-design.md`

## Global Constraints
- All chapter folders follow exact naming: `docs/chapter{NN}-{kebab-topic}/`
- All images must be stored locally in `chapter{x}/assets/`, no hot-linking
- Written language is Thai; code blocks remain in C++/Arduino
- Each chapter must include: Introduction, Pin Connection, Code Example, Workshop
- Root README must link to all 28 chapters with Thai titles

## Review Focus
- Images downloaded may not include all diagrams if source sites use lazy-loading or SVG; fallback to text tables for pin connections.
- Chapter numbering must align with user-provided URL order.
- Workshop sections should have concrete tasks, not vague "try it yourself."
- Code examples must compile for ESP32-S3 using Arduino IDE (core 3.x compatible).
- Some URLs are duplicates (pinout); avoid content duplication between chapters 02 and 03.

---

### Task 1: Create Root README.md and Directory Structure

**Files:**
- Create: `docs/README.md`
- Create: 28 chapter directories + assets subdirectories

**Interfaces:**
- Consumes: Design doc chapter mapping
- Produces: `docs/README.md` as Table of Contents linking to all chapters

- [ ] **Step 1: Create `docs/README.md` with Table of Contents**

Write Thai-language root README with title "หลักสูตรเรียนรู้ ESP32-S3" and list all 28 chapters with clickable links:
```markdown
- [บทที่ 1: รู้จัก ESP32-S3 N16R8](./chapter01-esp32-s3-intro/README.md)
- [บทที่ 2: Pinout Reference](./chapter02-pinout-reference/README.md)
... etc
```

- [ ] **Step 2: Create all chapter directories and `assets/` subfolders**

Run:
```bash
mkdir -p docs/chapter01-esp32-s3-intro/assets
mkdir -p docs/chapter02-pinout-reference/assets
mkdir -p docs/chapter03-getting-started/assets
mkdir -p docs/chapter05-30832-2/assets
mkdir -p docs/chapter06-button-controlled-led/assets
mkdir -p docs/chapter07-servo-motor/assets
mkdir -p docs/chapter08-rfid/assets
mkdir -p docs/chapter09-rgb-led/assets
mkdir -p docs/chapter10-ir-sensor/assets
mkdir -p docs/chapter11-ldr-sensor/assets
mkdir -p docs/chapter12-joystick/assets
mkdir -p docs/chapter13-ultrasonic/assets
mkdir -p docs/chapter14-mq2-sensor/assets
mkdir -p docs/chapter15-4x4-keypad/assets
mkdir -p docs/chapter16-rotary-encoder/assets
mkdir -p docs/chapter17-oled-display/assets
mkdir -p docs/chapter18-buzzer/assets
mkdir -p docs/chapter19-rgb-led-module/assets
mkdir -p docs/chapter20-led-matrix/assets
mkdir -p docs/chapter21-7segment-1digit/assets
mkdir -p docs/chapter22-pir-motion/assets
mkdir -p docs/chapter23-rain-drop/assets
mkdir -p docs/chapter24-heart-rate/assets
mkdir -p docs/chapter25-momentary-button/assets
mkdir -p docs/chapter26-ws2812-rgb/assets
mkdir -p docs/chapter27-sound-detection/assets
mkdir -p docs/chapter28-soil-sensor/assets
```

- [ ] **Step 3: Verify directories exist**

Run: `ls -d docs/chapter*/assets | wc -l`
Expected: `28`

- [ ] **Step 4: Commit**

```bash
git add docs/README.md
git commit -m "docs: add curriculum root README and chapter directories"
```

---

### Task 2: Create Chapters 1–7 (Board Basics + GPIO)

**Files:**
- Create: `docs/chapter01-esp32-s3-intro/README.md`
- Create: `docs/chapter02-pinout-reference/README.md`
- Create: `docs/chapter03-getting-started/README.md`
- Create: `docs/chapter05-30832-2/README.md`
- Create: `docs/chapter06-button-controlled-led/README.md`
- Create: `docs/chapter07-servo-motor/README.md`
- Create: `docs/chapter01-esp32-s3-intro/assets/` (images downloaded)
- Create: `docs/chapter02-pinout-reference/assets/` (images downloaded)
- Create: `docs/chapter03-getting-started/assets/` (images downloaded)
- Create: `docs/chapter05-30832-2/assets/` (images downloaded)
- Create: `docs/chapter06-button-controlled-led/assets/` (images downloaded)
- Create: `docs/chapter07-servo-motor/assets/` (images downloaded)

**Interfaces:**
- Consumes: Task 1 directory structure
- Produces: 6 complete chapter READMEs with code examples

- [ ] **Step 1: Write chapter 1 (ESP32-S3 N16R8 Intro)**

In `docs/chapter01-esp32-s3-intro/README.md`, write Thai introduction covering:
- What ESP32-S3 is (dual-core Xtensa LX7, 240MHz, Wi-Fi + BLE 5)
- What N16R8 means (16MB Flash, 8MB PSRAM)
- Key features comparison with classic ESP32
- Image: board photo from robotics.org.za

- [ ] **Step 2: Download Chapter 1 images**

Attempt to download board photo from `https://www.robotics.org.za/ESP32-S3-N16R8` using curl/wget to `docs/chapter01-esp32-s3-intro/assets/`.

- [ ] **Step 3: Write chapter 2 (Pinout Reference)**

In `docs/chapter02-pinout-reference/README.md`, write pinout table covering:
- GPIO pins, ADC channels, SPI/I2C/UART defaults
- 5V/3.3V/GND locations
- Image: pinout diagram from oceanlabz.in

- [ ] **Step 4: Download Chapter 2 images**

Attempt download from pinout URL to `docs/chapter02-pinout-reference/assets/`.

- [ ] **Step 5: Write chapter 3 (Getting Started)**

In `docs/chapter03-getting-started/README.md`, write:
- Installing Arduino IDE + ESP32 board package (URL: `https://dl.espressif.com/dl/package_esp32_index.json`)
- Selecting board "ESP32S3 Dev Module"
- First sketch: Blink example with onboard LED (GPIO 2 for ESP32-S3-DevKitC)
- Image: Arduino IDE screenshot from oceanlabz.in

- [ ] **Step 6: Download Chapter 3 images**

Download from getting-started URL to `docs/chapter03-getting-started/assets/`.

- [ ] **Step 7: Write chapter 5 (30832-2)**

In `docs/chapter05-30832-2/README.md` — inspect oceanlabz.in/30832-2 first; write content for whatever module/topic it covers (likely a specific sensor module). Download images to `assets/`.

- [ ] **Step 8: Write chapter 6 (Button Controlled LED)**

In `docs/chapter06-button-controlled-led/README.md`, write:
- Push button input with internal pull-up
- Toggle LED on GPIO 2
- Wiring diagram explanation
- Code: `pinMode(buttonPin, INPUT_PULLUP)`, debounce logic
- Workshop: Make the LED toggle on each button press

- [ ] **Step 9: Download Chapter 6 images**

Download from button-controlled-led URL to `assets/`.

- [ ] **Step 10: Write chapter 7 (Servo Motor)**

In `docs/chapter07-servo-motor/README.md`, write:
- SG90 servo basics (PWM 50Hz, duty cycle 0.5ms–2.5ms)
- Using ESP32Servo or Servo library
- Code: sweep servo from 0° to 180°
- Workshop: Control servo angle with serial input

- [ ] **Step 11: Download Chapter 7 images**

Download from servo-motor URL to `assets/`.

- [ ] **Step 12: Verify all 6 chapters have README.md**

Run: `ls docs/chapter0{1,2,3,5,6,7}-*/README.md | wc -l`
Expected: `6`

- [ ] **Step 13: Commit**

```bash
git add docs/chapter0{1,2,3,5,6,7}-*/
git commit -m "docs: add chapters 1-7 (board basics + gpio)"
```

---

### Task 3: Create Chapters 8–14 (Sensors + RFID + RGB)

**Files:**
- Create: `docs/chapter08-rfid/README.md` + `assets/`
- Create: `docs/chapter09-rgb-led/README.md` + `assets/`
- Create: `docs/chapter10-ir-sensor/README.md` + `assets/`
- Create: `docs/chapter11-ldr-sensor/README.md` + `assets/`
- Create: `docs/chapter12-joystick/README.md` + `assets/`
- Create: `docs/chapter13-ultrasonic/README.md` + `assets/`
- Create: `docs/chapter14-mq2-sensor/README.md` + `assets/`

**Interfaces:**
- Consumes: Task 1 directory structure
- Produces: 7 complete chapter READMEs

- [ ] **Step 1: Write chapter 8 (RFID RC522)**

In `docs/chapter08-rfid/README.md`: MFRC522 library, SPI wiring, read UID example, Workshop: door lock simulation.

- [ ] **Step 2: Download Chapter 8 images**

From rfid URL to `assets/`.

- [ ] **Step 3: Write chapter 9 (RGB LED มือต่อ)**

In `docs/chapter09-rgb-led/README.md`: Common cathode/anode RGB LED with 3 PWM pins, code to fade colors. Workshop: color cycler.

- [ ] **Step 4: Download Chapter 9 images**

From rgb URL to `assets/`.

- [ ] **Step 5: Write chapter 10 (IR Sensor)**

In `docs/chapter10-ir-sensor/README.md`: IR obstacle avoidance sensor (digital out), wiring, code. Workshop: obstacle detection alarm.

- [ ] **Step 6: Download Chapter 10 images**

From ir-sensor URL to `assets/`.

- [ ] **Step 7: Write chapter 11 (LDR + ADC)**

In `docs/chapter11-ldr-sensor/README.md`: Photoresistor voltage divider, `analogRead()` on ADC1, Workshop: auto night light.

- [ ] **Step 8: Download Chapter 11 images**

From ldr URL to `assets/`.

- [ ] **Step 9: Write chapter 12 (Joystick)**

In `docs/chapter12-joystick/README.md`: 2-axis analog + push button, `analogRead()` for X/Y, `digitalRead()` for SW. Workshop: serial joystick position printer.

- [ ] **Step 10: Download Chapter 12 images**

From joystick URL to `assets/`.

- [ ] **Step 11: Write chapter 13 (Ultrasonic HC-SR04)**

In `docs/chapter13-ultrasonic/README.md`: Trigger/Echo timing, `pulseIn()`, distance calculation. Workshop: parking sensor with buzzer (prep for ch18).

- [ ] **Step 12: Download Chapter 13 images**

From ultrasonic URL to `assets/`.

- [ ] **Step 13: Write chapter 14 (MQ2 Gas Sensor)**

In `docs/chapter14-mq2-sensor/README.md`: Analog + digital output, calibration basics, `analogRead()`. Workshop: gas leak alarm.

- [ ] **Step 14: Download Chapter 14 images**

From mq2 URL to `assets/`.

- [ ] **Step 15: Verify 7 chapters exist**

Run: `ls docs/chapter{08,09,10,11,12,13,14}-*/README.md | wc -l`
Expected: `7`

- [ ] **Step 16: Commit**

```bash
git add docs/chapter{08,09,10,11,12,13,14}-*/
git commit -m "docs: add chapters 8-14 (sensors + rfid + rgb)"
```

---

### Task 4: Create Chapters 15–21 (Input Devices + Displays)

**Files:**
- Create: `docs/chapter15-4x4-keypad/README.md` + `assets/`
- Create: `docs/chapter16-rotary-encoder/README.md` + `assets/`
- Create: `docs/chapter17-oled-display/README.md` + `assets/`
- Create: `docs/chapter18-buzzer/README.md` + `assets/`
- Create: `docs/chapter19-rgb-led-module/README.md` + `assets/`
- Create: `docs/chapter20-led-matrix/README.md` + `assets/`
- Create: `docs/chapter21-7segment-1digit/README.md` + `assets/`

**Interfaces:**
- Consumes: Task 1 directory structure
- Produces: 7 complete chapter READMEs

- [ ] **Step 1: Write chapter 15 (4x4 Keypad)**

In `docs/chapter15-4x4-keypad/README.md`: Keypad library, row/column scanning, password entry example. Workshop: 4-digit PIN checker.

- [ ] **Step 2: Download Chapter 15 images**

From 4x4-keypad URL to `assets/`.

- [ ] **Step 3: Write chapter 16 (Rotary Encoder)**

In `docs/chapter16-rotary-encoder/README.md`: CLK/DT pins, interrupt-based or polling, count up/down. Workshop: volume knob with OLED display (cross-chapter).

- [ ] **Step 4: Download Chapter 16 images**

From rotary-encoder URL to `assets/`.

- [ ] **Step 5: Write chapter 17 (OLED Display SSD1306)**

In `docs/chapter17-oled-display/README.md`: I2C wiring (SDA/SCL), Adafruit SSD1306 library, text printing. Workshop: show sensor value on OLED.

- [ ] **Step 6: Download Chapter 17 images**

From oled-display URL to `assets/`.

- [ ] **Step 7: Write chapter 18 (Buzzer Active/Passive)**

In `docs/chapter18-buzzer/README.md`: Active vs passive buzzer, `tone()` / `noTone()`. Workshop: play simple melody.

- [ ] **Step 8: Download Chapter 18 images**

From buzzer URL to `assets/`.

- [ ] **Step 9: Write chapter 19 (RGB LED Module)**

In `docs/chapter19-rgb-led-module/README.md`: KY-016 or similar module with built-in resistors, PWM control. Workshop: mood lamp with serial commands.

- [ ] **Step 10: Download Chapter 19 images**

From rgb-led-module URL to `assets/`.

- [ ] **Step 11: Write chapter 20 (LED Matrix 8x8)**

In `docs/chapter20-led-matrix/README.md`: MAX7219 based matrix, LedControl library, scrolling text. Workshop: display custom emoji.

- [ ] **Step 12: Download Chapter 20 images**

From matrix-display URL to `assets/`.

- [ ] **Step 13: Write chapter 21 (7-Segment 1 Digit)**

In `docs/chapter21-7segment-1digit/README.md`: Common cathode, direct drive or 74HC595 shift register, digit display. Workshop: 0-9 counter.

- [ ] **Step 14: Download Chapter 21 images**

From 7-segment URL to `assets/`.

- [ ] **Step 15: Verify 7 chapters exist**

Run: `ls docs/chapter{15,16,17,18,19,20,21}-*/README.md | wc -l`
Expected: `7`

- [ ] **Step 16: Commit**

```bash
git add docs/chapter{15,16,17,18,19,20,21}-*/
git commit -m "docs: add chapters 15-21 (input devices + displays)"
```

---

### Task 5: Create Chapters 22–28 (Environment + Advanced Sensors)

**Files:**
- Create: `docs/chapter22-pir-motion/README.md` + `assets/`
- Create: `docs/chapter23-rain-drop/README.md` + `assets/`
- Create: `docs/chapter24-heart-rate/README.md` + `assets/`
- Create: `docs/chapter25-momentary-button/README.md` + `assets/`
- Create: `docs/chapter26-ws2812-rgb/README.md` + `assets/`
- Create: `docs/chapter27-sound-detection/README.md` + `assets/`
- Create: `docs/chapter28-soil-sensor/README.md` + `assets/`

**Interfaces:**
- Consumes: Task 1 directory structure
- Produces: 7 complete chapter READMEs

- [ ] **Step 1: Write chapter 22 (PIR Motion Sensor)**

In `docs/chapter22-pir-motion/README.md`: HC-SR501 or similar, digital output, retrigger modes. Workshop: motion-activated LED.

- [ ] **Step 2: Download Chapter 22 images**

From pir-motion URL to `assets/`.

- [ ] **Step 3: Write chapter 23 (Rain Drop Sensor)**

In `docs/chapter23-rain-drop/README.md`: Analog + digital output, water detection. Workshop: rain alarm.

- [ ] **Step 4: Download Chapter 23 images**

From rain-drop URL to `assets/`.

- [ ] **Step 5: Write chapter 24 (Heart Rate Sensor)**

In `docs/chapter24-heart-rate/README.md`: Pulse sensor (MAX30100/MAX10205 or analog), analog reading, BPM calculation basics. Workshop: simple heart rate monitor.

- [ ] **Step 6: Download Chapter 24 images**

From heart-rate URL to `assets/`.

- [ ] **Step 7: Write chapter 25 (Momentary Push Button)**

In `docs/chapter25-momentary-button/README.md`: Similar to ch06 but focused on momentary action (e.g., one-shot trigger). Workshop: start/stop timer with single button.

- [ ] **Step 8: Download Chapter 25 images**

From momentary-push-button URL to `assets/`.

- [ ] **Step 9: Write chapter 26 (WS2812 RGB LED Strip)**

In `docs/chapter26-ws2812-rgb/README.md`: NeoPixel / FastLED library, one-wire protocol, addressable LEDs. Workshop: rainbow chase effect.

- [ ] **Step 10: Download Chapter 26 images**

From ws2812-rgb-led URL to `assets/`.

- [ ] **Step 11: Write chapter 27 (Sound Detection Sensor)**

In `docs/chapter27-sound-detection/README.md`: KY-037 or similar, analog/digital outputs, threshold tuning. Workshop: clap-activated light.

- [ ] **Step 12: Download Chapter 27 images**

From sound-detection URL to `assets/`.

- [ ] **Step 13: Write chapter 28 (Soil Moisture Sensor)**

In `docs/chapter28-soil-sensor/README.md`: Capacitive vs resistive sensor, analog reading, corrosion warning. Workshop: plant moisture alarm.

- [ ] **Step 14: Download Chapter 28 images**

From soil-sensor URL to `assets/`.

- [ ] **Step 15: Verify all 7 chapters exist**

Run: `ls docs/chapter{22,23,24,25,26,27,28}-*/README.md | wc -l`
Expected: `7`

- [ ] **Step 16: Commit**

```bash
git add docs/chapter{22,23,24,25,26,27,28}-*/
git commit -m "docs: add chapters 22-28 (environment + advanced sensors)"
```

---

### Task 6: Final Verification and Image Download Fallback

**Files:**
- Modify: Possible chapter READMEs for fallback image placeholders

**Interfaces:**
- Consumes: All 28 chapter READMEs
- Produces: Verified complete curriculum

- [ ] **Step 1: Count total README files**

Run: `find docs/chapter* -name "README.md" | wc -l`
Expected: `28`

- [ ] **Step 2: Count total asset directories**

Run: `find docs/chapter* -type d -name assets | wc -l`
Expected: `28`

- [ ] **Step 3: Check for missing images**

Run: `find docs/chapter* -type f | grep -v README.md | wc -l`
If count is low, some images failed to download. For any chapter `assets/` folder that is empty, add a note in the chapter README: "รูปภาพประกอบสามารถดูได้จาก [source URL]" as fallback.

- [ ] **Step 4: Verify root README links work**

Run: `grep -c "chapter" docs/README.md`
Expected: at least 28 link references

- [ ] **Step 5: Final commit**

```bash
git add docs/
git commit -m "docs: complete esp32-s3 curriculum with 28 chapters"
```

---

**Self-Review Check:**
1. Spec coverage: All 28 chapters mapped from URLs → tasks 2-5. ✓
2. Step scan: Each step names exact file path and content type. ✓
3. Type consistency: N/A (documentation only). ✓
4. Review Focus: Image download gaps addressed in Task 6 Step 3 fallback. ✓
5. Proportion: Plan is concise, content generation delegated to native execution. ✓

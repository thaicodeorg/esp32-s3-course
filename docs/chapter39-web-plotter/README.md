# บทที่ 39: Web Serial Plotter กับ ESP32-S3

## บทนำและหลักการทำงาน

Web Serial Plotter ใช้แสดงกราฟข้อมูล Real-time ผ่าน Browser ใช้ Web Serial API (Chrome/Edge) หรือ WebSocket ส่งข้อมูลจาก ESP32-S3 ไปยัง Web Page

## วิธีที่ 1: Web Serial API (Chrome/Edge เท่านั้น)

### HTML/JavaScript

```html
<!DOCTYPE html>
<html>
<head>
  <title>ESP32-S3 Serial Plotter</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: Arial; padding: 20px; }
    #connectBtn { padding: 10px 20px; font-size: 16px; }
    canvas { max-width: 100%; }
  </style>
</head>
<body>
  <h1>ESP32-S3 Serial Plotter</h1>
  <button id="connectBtn" onclick="connect()">Connect Serial</button>
  <div>Baud: <input type="number" id="baud" value="115200"></div>
  <canvas id="chart" width="800" height="400"></canvas>
  <script>
    let port, reader, inputDone, inputStream;
    const ctx = document.getElementById('chart').getContext('2d');
    const chart = new Chart(ctx, {
      type: 'line',
      data: { labels: [], datasets: [{ label: 'Value', data: [], borderColor: 'blue', fill: false }] },
      options: { animation: false, scales: { x: { display: false }, y: { beginAtZero: true } } }
    });
    
    async function connect() {
      try {
        port = await navigator.serial.requestPort();
        await port.open({ baudRate: parseInt(document.getElementById('baud').value) });
        
        const decoder = new TextDecoderStream();
        inputDone = port.readable.pipeTo(decoder.writable);
        inputStream = decoder.readable;
        reader = inputStream.getReader();
        
        readLoop();
        document.getElementById('connectBtn').textContent = 'Connected';
      } catch (e) {
        console.error(e);
      }
    }
    
    async function readLoop() {
      while (true) {
        const { value, done } = await reader.read();
        if (done) break;
        const lines = value.trim().split('\n');
        for (const line of lines) {
          const val = parseFloat(line);
          if (!isNaN(val)) {
            chart.data.labels.push(chart.data.labels.length);
            chart.data.datasets[0].data.push(val);
            if (chart.data.labels.length > 100) {
              chart.data.labels.shift();
              chart.data.datasets[0].data.shift();
            }
            chart.update('none');
          }
        }
      }
    }
  </script>
</body>
</html>
```

### ESP32-S3 Code

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  // ส่งค่า 3 ค่า คั่นด้วย comma
  float v1 = sin(millis() * 0.001) * 100;
  float v2 = cos(millis() * 0.001) * 100;
  float v3 = sin(millis() * 0.002) * 50 + 50;
  
  Serial.printf("%.2f,%.2f,%.2f\n", v1, v2, v3);
  delay(50);
}
```

## วิธีที่ 2: WebSocket (รองรับทุก Browser)

### ESP32-S3 Code

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <WebSocketsServer.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

WebServer server(80);
WebSocketsServer webSocket = WebSocketsServer(81);

void webSocketEvent(uint8_t num, WStype_t type, uint8_t * payload, size_t length) {
  if (type == WStype_CONNECTED) {
    Serial.printf("Client %u connected\n", num);
  }
}

void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "PASS");
  while (WiFi.status() != WL_CONNECTED) delay(500);
  
  server.on("/", []() {
    server.send(200, "text/html", htmlPage);
  });
  server.begin();
  webSocket.begin();
  webSocket.onEvent(webSocketEvent);
}

void loop() {
  server.handleClient();
  webSocket.loop();
  
  static unsigned long lastSend = 0;
  if (millis() - lastSend > 50) {
    lastSend = millis();
    float v = sin(millis() * 0.001) * 100;
    String json = "{\"value\":" + String(v) + "}";
    webSocket.broadcastTXT(json);
  }
}

const char htmlPage[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
  <canvas id="chart" width="800" height="400"></canvas>
  <script>
    const ws = new WebSocket('ws://' + location.hostname + ':81');
    const ctx = document.getElementById('chart').getContext('2d');
    const chart = new Chart(ctx, {
      type: 'line', data: { datasets: [{ label: 'Value', data: [], borderColor: 'red', fill: false }] },
      options: { animation: false, scales: { x: { display: false } } }
    });
    ws.onmessage = (e) => {
      const data = JSON.parse(e.data);
      chart.data.labels.push(chart.data.labels.length);
      chart.data.datasets[0].data.push(data.value);
      if (chart.data.labels.length > 100) { chart.data.labels.shift(); chart.data.datasets[0].data.shift(); }
      chart.update('none');
    };
  </script>
</body>
</html>
)rawliteral";
```

## Library ที่ต้องการ

- `WebSocketsServer` by Markus Sattler (Library Manager)

## Workshop

1. ทดสอบ Web Serial Plotter (Chrome) กับข้อมูล sine wave
2. สร้าง Multi-channel Plotter (3-4 เส้นกราฟ)
3. ใช้ WebSocket Plotter รองรับทุก Browser
4. สร้าง Dashboard แสดงค่า Sensor Real-time
4. บันทึกข้อมูลลง CSV ผ่าน Browser

## อ้างอิง
- [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
- [WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [Newbiely Web Plotter](https://newbiely.com/tutorials/esp32-s3/esp32-s3-web-plotter)

# บทที่ 31: MQTT Communication กับ ESP32-S3

## บทนำและหลักการทำงาน

**MQTT (Message Queuing Telemetry Transport)** เป็นโปรโตคอล messaging แบบ lightweight สำหรับ IoT ใช้รูปแบบ **Publish/Subscribe** เหมาะสำหรับเครือข่ายที่ bandwidth ต่ำหรือไม่เสถียร

องค์ประกอบหลัก:
- **Broker**: Server กลางจัดการ message (เช่น Mosquitto, EMQX, HiveMQ)
- **Publisher**: ส่งข้อมูลไปที่ Topic
- **Subscriber**: รับข้อมูลจาก Topic ที่สนใจ
- **Topic**: ชื่อช่องสัญญาณ (เช่น `home/livingroom/temperature`)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- MQTT Broker (Mosquitto บน PC, หรือ Cloud: HiveMQ, EMQX, AWS IoT)

## Library ที่ต้องการ

ติดตั้งผ่าน Library Manager:
- **PubSubClient** by Nick O'Leary

## โค้ดตัวอย่าง: MQTT Publisher/Subscriber

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
const char* mqtt_server = "broker.hivemq.com";  // Public broker สำหรับทดสอบ
// หรือใช้ IP ของ Mosquitto บน PC: "192.168.1.100"

WiFiClient espClient;
PubSubClient client(espClient);

const char* topic_pub = "esp32s3/sensor/data";
const char* topic_sub = "esp32s3/control/led";

unsigned long lastMsg = 0;
int value = 0;

void callback(char* topic, byte* payload, unsigned int length) {
  String message;
  for (int i = 0; i < length; i++) {
    message += (char)payload[i];
  }
  
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  Serial.println(message);
  
  if (message == "ON") {
    digitalWrite(2, HIGH);
  } else if (message == "OFF") {
    digitalWrite(2, LOW);
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
  
  WiFi.begin("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected");
  
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    String clientId = "ESP32S3-" + String(random(0xffff), HEX);
    if (client.connect(clientId.c_str())) {
      Serial.println("connected");
      client.subscribe(topic_sub);
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();
  
  unsigned long now = millis();
  if (now - lastMsg > 5000) {
    lastMsg = now;
    String payload = "{\"value\":" + String(value++) + ",\"time\":" + String(millis()) + "}";
    client.publish(topic_pub, payload.c_str());
    Serial.println("Published: " + payload);
  }
}
```

## MQTT Topic Design

```
home/
  livingroom/
    temperature     ← Publisher: DHT22 sensor
    humidity        ← Publisher: DHT22 sensor
    light           ← Subscriber: LED control
  bedroom/
    temperature
    motion          ← Publisher: PIR sensor
  garage/
    door            ← Subscriber: Garage door control
```

## Workshop

1. **Install Mosquitto**: ติดตั้ง MQTT Broker บน PC (`mosquitto -v`)
2. **Test with MQTT Explorer**: ใช้ GUI client ทดสอบ publish/subscribe
3. **Sensor Publishing**: ส่งค่า DHT22 / Soil moisture ทุก 30 วินาที
3. **LED Control**: ควบคุม LED ผ่าน MQTT message
4. **Home Assistant**: ผสานกับ Home Assistant ผ่าน MQTT Discovery

## MQTT over TLS (Secure)

```cpp
#include <WiFiClientSecure.h>

WiFiClientSecure espClient;
PubSubClient client(espClient);

// โหลด CA certificate
espClient.setCACert(ca_cert);
// หรือ skip verification (ไม่แนะนำ production)
espClient.setInsecure();

client.setServer("your-broker.com", 8883);  // Port 8883 สำหรับ TLS
```

## Workshop

1. ติดตั้ง Mosquitto broker บนเครื่อง
2. ทดสอบ Pub/Sub ด้วย MQTT Explorer
3. สร้างระบบควบคุม LED ผ่าน MQTT
4. ส่งข้อมูล DHT22 ไป MQTT ทุก 30 วินาที
4. (ขั้นสูง) ใช้ TLS กับ Cloud broker (HiveMQ Cloud, EMQX)

## อ้างอิง
- [Newbiely ESP32-S3 MQTT](https://newbiely.com/tutorials/esp32-s3/esp32-s3-mqtt)
- [PubSubClient Library](https://pubsubclient.knolleary.net/)
- [MQTT Essentials](https://www.hivemq.com/mqtt-essentials/)

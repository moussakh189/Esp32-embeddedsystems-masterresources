# Esp32-embeddedsystems-masterresources

#  ESP32 & Embedded Systems — Master Resource List
> Curated from the robotics, IoT, and maker community. Built with love by a TAZROUT dev.  
> *"The best embedded engineers aren't those who memorize datasheets — they're those who know where to look."*

---

##  Table of Contents

1. [Official Documentation](#-official-documentation)
2. [Simulators & Online Tools](#-simulators--online-tools)
3. [YouTube Channels](#-youtube-channels)
4. [Books](#-books-the-ones-that-actually-matter)
5. [Courses & Learning Paths](#-courses--learning-paths)
6. [Key Libraries](#-key-libraries)
7. [MQTT & IoT Protocols](#-mqtt--iot-protocols)
8. [Community & Forums](#-community--forums)
9. [GitHub Repositories Worth Studying](#-github-repositories-worth-studying)
10. [Tools & IDEs](#-tools--ides)
11. [Cheatsheets & References](#-cheatsheets--references)
12. [Podcasts & Newsletters](#-podcasts--newsletters)
13. [Arabic & French Resources](#-arabic--french-resources)
14. [TAZROUT-Specific Stack](#-tazrout-specific-stack)

---

## Official Documentation

| Resource | URL | Why It Matters |
|----------|-----|----------------|
| **ESP32 Arduino Core** | [docs.espressif.com/arduino-esp32](https://docs.espressif.com/projects/arduino-esp32) | The ground truth for all Arduino-ESP32 APIs |
| **Espressif IDF Docs** | [docs.espressif.com/esp-idf](https://docs.espressif.com/projects/esp-idf/en/latest/) | Go deeper than Arduino — raw IDF for professionals |
| **ESP32 Technical Reference Manual** | [espressif.com/documentation](https://www.espressif.com/en/support/documents/technical-documents) | The full datasheet. Dense. Necessary. |
| **ArduinoJson Docs** | [arduinojson.org/v7/doc](https://arduinojson.org/v7/doc/) | Best JSON library for embedded. Read the docs, not Stack Overflow |
| **PubSubClient (MQTT)** | [pubsubclient.knolleary.net](https://pubsubclient.knolleary.net/) | MQTT for Arduino — the community standard |
| **RadioHead Library** | [airspayce.com/mikem/arduino/RadioHead](http://www.airspayce.com/mikem/arduino/RadioHead/) | Low-level radio (LoRa, FSK, etc.) |
| **LoRa Library (Sandeep Mistry)** | [github.com/sandeepmistry/arduino-LoRa](https://github.com/sandeepmistry/arduino-LoRa) | Simple LoRa SX1276 for Arduino |

---

## Simulators & Online Tools

| Tool | URL | Best For |
|------|-----|----------|
| **Wokwi** ⭐ | [wokwi.com](https://wokwi.com) | Full ESP32/Arduino/STM32 simulation — best in class |
| **Tinkercad Circuits** | [tinkercad.com/circuits](https://www.tinkercad.com/circuits) | Beginner-friendly, great for breadboard logic |
| **Falstad Circuit Simulator** | [falstad.com/circuit](https://www.falstad.com/circuit/) | Visualize analog circuits and signals in real time |
| **EasyEDA** | [easyeda.com](https://easyeda.com) | Schematic + PCB design, free, browser-based |
| **KiCad** | [kicad.org](https://www.kicad.org) | Industry-grade open source PCB design |
| **MQTT Explorer** | [mqtt-explorer.com](https://mqtt-explorer.com/) | Desktop MQTT client — indispensable for debugging |
| **HiveMQ Web Client** | [hivemq.com/demos/websocket-client](https://www.hivemq.com/demos/websocket-client/) | Browser MQTT testing, no install |
| **Node-RED** | [nodered.org](https://nodered.org) | Visual flow-based IoT programming, pairs with MQTT |
| **Serial Monitor (Web)** | [googlechromelabs.github.io/serial-terminal](https://googlechromelabs.github.io/serial-terminal/) | Browser-based serial — no IDE needed |

---

##  YouTube Channels

### For ESP32 & Arduino
| Channel | Why Follow |
|---------|-----------|
| **Random Nerd Tutorials** | The most complete ESP32 tutorial channel. Period. |
| **Andreas Spiess ("The guy with the Swiss accent")** ⭐ | Deep dives, LoRa, IoT theory. Highly technical and honest. |
| **DroneBot Workshop** | WiFi, MQTT, sensors — practical project focus |
| **Paul McWhorter** | Patient, detailed — great for absolute beginners |
| **Unexpected Maker** | Advanced ESP32 features, custom hardware |
| **Kevin Darrah** | Great for understanding ESP32 power, PCB design |

### For Embedded Systems (Beyond ESP32)
| Channel | Why Follow |
|---------|-----------|
| **Phil's Lab** ⭐ | STM32, embedded C, signal processing — professional level |
| **Jacob Sorber** | C for embedded, OS concepts, no-nonsense |
| **Low Level Learning** | Memory, pointers, bare-metal — learn what's under the hood |
| **Ben Eater** | Build everything from scratch. Logic gates → CPU. Legendary. |
| **Embedded with Elliot (Hackaday)** | Weekly embedded systems deep dives |

---

##  Books (The Ones That Actually Matter)

### Beginner — Getting Solid Foundations
- **"Programming Arduino: Getting Started with Sketches"** — Simon Monk  
  *Quick, clear, gets you productive fast*

- **"Exploring Arduino"** — Jeremy Blum  
  *Best structured intro, mixes theory with projects*

### Intermediate — ESP32 & IoT
- **"Internet of Things with ESP32"** — Agus Kurniawan  
  *Covers WiFi, MQTT, BLE, sensors — practical focus*

- **"Building IoT Projects with ESP8266/ESP32"** — Agus Kurniawan  
  *Good project-based learning*

### Advanced — Real Embedded Systems Engineering
- **"Making Embedded Systems"** — Elecia White ⭐  
  *The embedded engineer's bible. State machines, hardware abstraction, design patterns — everything TAZROUT uses*

- **"Programming Embedded Systems in C and C++"** — Michael Barr  
  *Classic. Practical C for bare-metal work*

- **"The Pragmatic Programmer"** — Hunt & Thomas  
  *Not embedded-specific, but changes how you write every line of code*

- **"Clean Code"** — Robert C. Martin  
  *Write firmware that doesn't embarrass you 6 months later*

- **"Real-Time C++"** — Christopher Kormanyos  
  *Modern C++ for embedded — if you want to go deep*

---

##  Courses & Learning Paths

| Course | Platform | Level |
|--------|----------|-------|
| **Embedded Systems - Shape the World** | edX (UT Austin) ⭐ | Beginner → Intermediate |
| **Intro to RTOS** | DigiKey/Shawn Hymel | Intermediate |
| **ESP32 & Arduino Masterclass** | Udemy (various instructors) | Beginner |
| **MPLAB & PIC32 Embedded C** | Microchip University | Intermediate |
| **Bare-metal Embedded C** | Udemy - FastBit Academy | Advanced |
| **FreeRTOS Real-Time Programming** | Udemy | Advanced |
| **Coursera: Embedded Software and Hardware Architecture** | Coursera (CU Boulder) | Intermediate |


---

##  Key Libraries

### Sensors
```
DHT sensor library          — Adafruit     (DHT11, DHT22)
Adafruit_BME280             — Adafruit     (temp, humidity, pressure)
OneWire + DallasTemperature                (DS18B20 waterproof sensors)
Adafruit_ADS1X15            — Adafruit     (ADC expander, high-res analog)
```

### Communication
```
PubSubClient                — Nick O'Leary  (MQTT)
ArduinoJson                 — Bblanchon     (JSON parsing/serialization)
arduino-LoRa                — Sandeep M.    (SX1276/1278 LoRa)
AsyncTCP + ESPAsyncWebServer               (Non-blocking web server)
WiFiManager                                (WiFi config via captive portal)
```

### Storage & Time
```
SPIFFS / LittleFS                          (On-board flash filesystem)
Preferences                                (ESP32 NVS storage)
NTPClient                                  (Network time sync)
RTClib                      — Adafruit     (RTC modules DS1307, DS3231)
```

### Display
```
Adafruit_SSD1306                           (OLED I2C displays)
TFT_eSPI                                   (TFT displays, high performance)
U8g2lib                                    (Universal display library)
```

### Power & System
```
ESP32 Sleep Modes           — built-in     (Deep sleep, light sleep)
Ticker                      — built-in     (Timed callbacks)
FreeRTOS                    — built-in     (Tasks, queues, semaphores)
```

---

## MQTT & IoT Protocols

| Resource | URL | What It Teaches |
|----------|-----|-----------------|
| **MQTT Essentials (HiveMQ)** ⭐ | [hivemq.com/mqtt-essentials](https://www.hivemq.com/mqtt-essentials/) | The definitive MQTT guide — 11 parts, free |
| **Mosquitto Broker** | [mosquitto.org](https://mosquitto.org) | The standard open-source MQTT broker |
| **Home Assistant MQTT Docs** | [home-assistant.io/integrations/mqtt](https://www.home-assistant.io/integrations/mqtt/) | Real-world MQTT integration reference |
| **LoRaWAN Spec** | [lora-alliance.org](https://lora-alliance.org/resource-hub/) | Official LoRaWAN architecture and specs |
| **The Things Network** | [thethingsnetwork.org/docs](https://www.thethingsnetwork.org/docs/) | LoRaWAN community network + excellent docs |



---

##  Community & Forums

| Community | URL | Best For |
|-----------|-----|----------|
| **ESP32 Forum** ⭐ | [esp32.com](https://esp32.com) | Official community, Espressif devs participate |
| **Arduino Forum** | [forum.arduino.cc](https://forum.arduino.cc) | Huge community, all levels |
| **Reddit r/esp32** | [reddit.com/r/esp32](https://www.reddit.com/r/esp32) | Active, friendly, quick answers |
| **Reddit r/embedded** | [reddit.com/r/embedded](https://www.reddit.com/r/embedded) | Professional embedded discussion |
| **Hackaday.io** | [hackaday.io](https://hackaday.io) | Project showcase + deep technical blogs |
| **Instructables** | [instructables.com](https://www.instructables.com) | Step-by-step projects |
| **PlatformIO Community** | [community.platformio.org](https://community.platformio.org) | Best for PlatformIO users |
| **Stack Overflow (embedded-c tag)** | [stackoverflow.com/questions/tagged/embedded-c](https://stackoverflow.com/questions/tagged/embedded-c) | Technical Q&A |

---

##  GitHub Repositories Worth Studying

| Repository | Why Study It |
|------------|-------------|
| **[espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)** | The ESP32 Arduino core itself — read the source |
| **[knolleary/pubsubclient](https://github.com/knolleary/pubsubclient)** | Clean MQTT implementation — good code to learn from |
| **[bblanchon/ArduinoJson](https://github.com/bblanchon/ArduinoJson)** | Legendary embedded JSON library |
| **[Hieromon/AutoConnect](https://github.com/Hieromon/AutoConnect)** | WiFi provisioning done right |
| **[agungferdi/Smart_Farming](https://github.com/agungferdi/Smart_Farming)** | ESP32 + MQTT + farming — architecture reference |
| **[arendst/Tasmota](https://github.com/arendst/Tasmota)** ⭐ | Production ESP32/ESP8266 firmware — read this to see what professional embedded looks like |
| **[esphome/esphome](https://github.com/esphome/esphome)** | YAML-driven ESP32 firmware — modern IoT patterns |
| **[pilotak/LazyGardener](https://github.com/pilotak/LazyGardener)** | ESP32 irrigation system — directly relevant |

---

## 🛠️ Tools & IDEs

| Tool | Purpose | Level |
|------|---------|-------|
| **Arduino IDE 2.x** ⭐ | Primary ESP32 development | Beginner → Intermediate |
| **PlatformIO (VS Code)** ⭐ | Professional embedded IDE, dependency management | Intermediate → Advanced |
| **ESP-IDF** | Espressif's native framework, full power | Advanced |
| **VS Code + C/C++ Extension** | Code editor with IntelliSense | All levels |
| **Saleae Logic Analyzer** | Hardware debugging, signal capture | Intermediate |
| **esptool.py** | Flash ESP32 from command line | Intermediate |
| **Minicom / PuTTY** | Serial terminal for Linux/Windows | All levels |
| **Wireshark** | Network packet analysis (WiFi debugging) | Advanced |
| **Git + GitHub** | Version control — non-negotiable | All levels |



---

## Cheatsheets & References

| Resource | URL |
|----------|-----|
| **ESP32 Pinout (Random Nerd)** ⭐ | [randomnerdtutorials.com/esp32-pinout-reference-gpios](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/) |
| **ESP32 ADC Pins Reference** | [randomnerdtutorials.com/esp32-adc-analog-read-arduino-ide](https://randomnerdtutorials.com/esp32-adc-analog-read-arduino-ide/) |
| **MQTT QoS Levels Explained** | [hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels](https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/) |
| **LoRa Spreading Factor Calculator** | [rfwireless-world.com](https://www.rfwireless-world.com/calculators/LoRa-Spreading-Factor-Calculator.html) |
| **Ohm's Law Calculator** | [omnicalculator.com/physics/ohms-law](https://www.omnicalculator.com/physics/ohms-law) |
| **JSON Validator** | [jsonlint.com](https://jsonlint.com) |
| **CRON Expression Generator** | [crontab.guru](https://crontab.guru) *(for scheduled tasks)* |
| **Regex Tester** | [regex101.com](https://regex101.com) |
| **ASCII Table** | [asciitable.com](https://www.asciitable.com) |
| **Bit Manipulation Reference** | [graphics.stanford.edu/~seander/bithacks.html](https://graphics.stanford.edu/~seander/bithacks.html) |




## Podcasts & Newsletters

| Resource | Type | Why Listen |
|----------|------|-----------|
| **Embedded.fm** ⭐ | Podcast | Industry professionals, real embedded careers and projects |
| **The Amp Hour** | Podcast | Electronics engineering, hardware startups |
| **Hackaday Podcast** | Podcast | Weekly maker/hardware news |
| **TLDR Newsletter** | Newsletter | Tech news including embedded/IoT |
| **Espressif Newsletter** | Newsletter | [espressif.com/en/news/newsletter](https://www.espressif.com/en/news/newsletter) — ESP32 updates direct from source |

---


## 🌱 TAZROUT-Specific Stack

*Resources that directly powered this project.*

| Component | Library / Tool | Resource |
|-----------|---------------|----------|
| ESP32 Firmware | Arduino IDE + PlatformIO | [docs.espressif.com](https://docs.espressif.com) |
| Simulation | **Wokwi** | [wokwi.com](https://wokwi.com) |
| LoRa Radio (SX1276) | arduino-LoRa | [github.com/sandeepmistry/arduino-LoRa](https://github.com/sandeepmistry/arduino-LoRa) |
| MQTT Communication | PubSubClient | [pubsubclient.knolleary.net](https://pubsubclient.knolleary.net) |
| JSON Payloads | ArduinoJson v7 | [arduinojson.org](https://arduinojson.org) |
| Soil Moisture (analog) | ADC + map() | [randomnerdtutorials.com/esp32-adc](https://randomnerdtutorials.com/esp32-adc-analog-read-arduino-ide/) |
| Temp/Humidity (DHT22) | Adafruit DHT | [github.com/adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library) |
| Gateway (Raspberry Pi) | Mosquitto MQTT | [mosquitto.org](https://mosquitto.org) |
| ET Model Reference | FAO-56 Paper | [fao.org/3/X0490E/x0490e00.htm](http://www.fao.org/3/X0490E/x0490e00.htm) |

---

## 🧭 Suggested Learning Path

For someone starting from zero and aiming to build production IoT systems:

```
Week 1-2   → Arduino basics, GPIO, Serial, state machines (millis pattern)
Week 3-4   → Sensors (analog + digital), data structures, JSON
Week 5-6   → WiFi, MQTT (pub/sub), error handling, reconnection logic
Week 7-8   → LoRa, long-range comms, gateway architecture
Week 9-10  → FreeRTOS tasks, power management, deep sleep
Week 11-12 → PCB design (KiCad), OTA updates, production hardening
Beyond     → ESP-IDF, bare-metal C, RTOS internals
```

---

*Compiled by KHENFRI Moussa — TAZROUT ESP32 Module Developer*  | NSCS Incubator | 2025–2026*

```

<div align="center">

<img src="docs/banner.svg?v=1" alt="Rugby Wearable IoT - GPS and motion tracking over 4G LTE" width="100%">

<img src="docs/assets/badges.svg?v=1" alt="Lilygo A7670G, 4G LTE, MQTT, FreeRTOS, Arduino, Altium Designer">

</div>

---

<img src="docs/assets/h-overview.svg?v=1" alt="Overview" width="100%">

**Rugby Wearable IoT** is a wearable device for monitoring the performance of rugby players. It is small enough to be embedded in the player's gear, so it can collect data during training and matches without getting in the way. It measures the **orientation** of the player and the **GPS position**, and sends both over the **cellular network** using **MQTT**.

The goal is to build real data of rugby players in action, as a base for later analysis and machine learning: performance evaluation, behavior classification and training optimization. This repository shows the hardware, the enclosure and the firmware of the prototype.

- **Orientation** from a BNO055 IMU, as Euler angles on three axes.
- **Position** from a NEO-M8N GPS module.
- **4G LTE connection** through the A7670G modem of the Lilygo board.
- **Local display:** an OLED shows the position and the orientation on the device.
- **Battery powered** with a 18650 Li-ion cell.
- **Custom carrier board** designed in Altium Designer and a **3D-printed case** designed in SolidWorks.

<img src="docs/assets/h-how.svg?v=1" alt="How it works" width="100%">

<img src="docs/assets/architecture.svg?v=1" alt="Rugby Wearable IoT architecture, from the sensors to the MQTT broker" width="100%">

The Lilygo T-A7670G board reads the IMU and the GPS and shows them on the OLED. Every 5 seconds it publishes a JSON message to an MQTT broker through the 4G modem, with the three orientation angles and the latitude and longitude. If the connection drops, it reconnects by itself.

The cloud backend planned for the project is AWS IoT. The firmware published here uses a public test broker, so it can be tried without any account.

<img src="docs/assets/h-hardware.svg?v=1" alt="Hardware" width="100%">

| Block | Implementation |
|---|---|
| Main board | Lilygo T-A7670G (ESP32 and A7670G 4G modem) |
| Orientation | BNO055 IMU, I2C, Euler angles |
| Position | NEO-M8N GPS, UART |
| Display | SSD1306 OLED, I2C |
| Network | 4G LTE, data connection with a Bitel APN |
| Protocol | MQTT, one message every 5 s |
| Power | 18650 Li-ion cell in the holder of the Lilygo board |
| Carrier board | 45 mm wide, with a header for each sensor and the display |

<p align="center">
  <img src="docs/photos/render-3d.jpg?v=1" alt="3D view of the carrier board with the Lilygo board and its battery" width="49%">
  <img src="docs/photos/pcb-layout.jpg?v=1" alt="Layout of the carrier board, 45 mm wide" width="35%">
</p>

The carrier board, named "Prototipo MGC-Sport", holds the Lilygo board on two rows of pins and has three 4-pin headers for the GPS, the IMU and the OLED. The [schematic](schematic/Rugby_Wearable_IoT.pdf) is included as a PDF.

<p align="center">
  <img src="docs/photos/board-top.jpg?v=1" alt="Assembled board with the Lilygo module and the battery" width="100%">
</p>

<p align="center">
  <img src="docs/photos/board-sensors.jpg?v=1" alt="Board running with the OLED display and the GPS module" width="49%">
  <img src="docs/photos/board-side.jpg?v=1" alt="Side view of the assembled board" width="49%">
</p>

<img src="docs/assets/h-enclosure.svg?v=1" alt="Enclosure" width="100%">

The case is 3D printed and was designed in SolidWorks. The files in [`mechanical`](mechanical) include the base, the sliding piece, the antenna support and the lid. The lid has a window for the OLED and the base holds the board on standoffs.

<p align="center">
  <img src="docs/photos/case-blue-open.jpg?v=1" alt="Blue cases open, showing the boards inside" width="100%">
</p>

<p align="center">
  <img src="docs/photos/case-blue-closed.jpg?v=1" alt="Two blue cases with power switch and OLED window" width="100%">
</p>

<img src="docs/assets/h-evolution.svg?v=1" alt="Design evolution" width="100%">

Two versions of the case were built. The violet one has the OLED window. The blue ones add a power switch next to the display, and two units were built and tested side by side.

<p align="center">
  <img src="docs/photos/case-purple-closed.jpg?v=1" alt="Violet case with the OLED showing data" width="49%">
  <img src="docs/photos/case-purple-open.jpg?v=1" alt="Violet case open" width="24%">
</p>

<p align="center">
  <img src="docs/photos/units-comparison.jpg?v=1" alt="Two boards running next to the violet case" width="100%">
</p>

<img src="docs/assets/h-firmware.svg?v=1" alt="Firmware" width="100%">

The firmware is written in Arduino for the ESP32 and uses FreeRTOS, with one task for each job:

- **Read angles:** reads the BNO055 over I2C.
- **Read GPS:** parses the NEO-M8N data.
- **Refresh OLED:** shows the position and the orientation.
- **Send MQTT:** keeps the connection and publishes the message.

The message has this form:

```json
{"x": 12.50, "y": -3.25, "z": 180.00, "lat": -12.000000, "lng": -77.000000}
```

There are two sketches:

- [`code/RugbySystem`](code/RugbySystem) is the main firmware, with the 4G connection and MQTT.
- [`code/RugbySystem_Test`](code/RugbySystem_Test) tests the sensors and the display without the network. It also reads the battery voltage.

It uses the TinyGSM, PubSubClient, Adafruit BNO055, Adafruit SSD1306 and TinyGPSPlus libraries. The APN, the broker and the topics are set at the top of the sketch. The repository has no credentials.

<img src="docs/assets/h-status.svg?v=1" alt="Status and next steps" width="100%">

The project is **experimental**. It is a platform to collect and validate data for future analysis with artificial intelligence.

- Generate datasets for machine learning models.
- Classify player behavior.
- Analyze performance and fatigue.
- Build cloud dashboards for analytics and visualization.

<img src="docs/assets/h-structure.svg?v=1" alt="Repository structure" width="100%">

```
docs/
  banner.svg      Banner
  assets/         Section headers, badges and diagram
  photos/         Board, cases and tests
code/
  RugbySystem/        Main firmware
  RugbySystem_Test/   Sensor and display test
mechanical/       Case parts (SolidWorks)
schematic/        Schematic (PDF)
```

Intended for educational and research purposes. License to be defined.

---

<div align="center">

Made by <a href="https://github.com/yafhers"><b>Yafhers Mendoza</b></a> · Electronic Engineer · FPGA · PCB Design · Embedded Systems

</div>

# 🚀 Army Surveillance & Utility Bot

## 📘 0.1 Pertinent Information

### 0.1.1 Coordinate Systems & Movement Logic

The proposed system uses a ground-based motion control architecture designed for reliable navigation in semi-structured environments such as rough terrain and restricted zones.

---

### 0.1.1.1 Ground Bot (Differential Drive / Cartesian Coordinates)

The surveillance bot operates on a 2D Cartesian plane (X, Y) using a differential drive mechanism.

#### Key Characteristics
- Powered by DC geared motors  
- Supports forward, backward, and turning motion  
- Enables in-place rotation for directional change  
- Suitable for uneven and rough terrain  

This system ensures simple yet effective navigation, making it ideal for remote surveillance operations.

---

### 0.1.1.2 Motion Control Logic

The bot follows command-based navigation using wireless communication.

#### Control Mechanism
- Commands transmitted via Wi-Fi / Bluetooth  
- Microcontroller interprets signals  
- Motor driver (L298N) controls wheel movement  

#### Basic Movement Functions
- Forward / Backward movement  
- Left / Right turning  
- Stop / Emergency halt  

This allows the operator to remotely control the bot in real time.

---

### 0.1.1.3 Sensor-Based Navigation Assistance

To improve safety and automation, the bot integrates basic sensing mechanisms.

#### Sensor Integration
- Ultrasonic sensor for obstacle detection  
- IR sensor (optional) for short-range detection  

#### Functionality
- Detects obstacles in front of the bot  
- Helps avoid collisions  
- Improves navigation reliability  

---

## 📘 0.2 Component Analysis & Specifications

### 0.2.1 Basic System Components

| Sl.No | Component | Description | Function | Objective | Constraint |
|------|----------|------------|----------|-----------|------------|
| 1 | Chassis (Acrylic/Metal) | Base structure supporting all components | Provides structural stability |  | ✅ |
| 2 | DC Gear Motors | High torque motors for movement | Enable locomotion | ✅ |  |
| 3 | L298N Motor Driver | Dual H-bridge motor controller | Controls motor direction & speed | ✅ |  |
| 4 | ESP32-CAM | Microcontroller with camera module | Video streaming & control | ✅ |  |
| 5 | Ultrasonic Sensor | Distance measuring sensor | Obstacle detection |  | ✅ |
| 6 | Li-ion Battery (12V) | Rechargeable power source | Supplies power to system |  | ✅ |
| 7 | Wheels (Rubber) | 4WD wheel setup | Supports movement on rough terrain |  | ✅ |
| 8 | Wi-Fi Module (ESP32 inbuilt) | Wireless communication interface | Enables remote control & streaming | ✅ |  |

---

## 📘 0.2.2 Pertinent Information Gathering

| Sl.No | Component / Concept | Description | Reference |
|------|--------------------|------------|----------|
| 1 | Lithium-ion Battery | High energy density rechargeable battery used in portable systems | https://en.wikipedia.org/wiki/Lithium-ion_battery |
| 2 | ESP32 Microcontroller | Low-cost microcontroller with built-in Wi-Fi and Bluetooth | https://www.espressif.com/en/products/socs/esp32 |
| 3 | Ultrasonic Sensor | Measures distance using sound wave reflection | https://en.wikipedia.org/wiki/Ultrasonic_sensor |
| 4 | DC Motor | Converts electrical energy into mechanical motion | https://en.wikipedia.org/wiki/DC_motor |
| 5 | Wireless Communication | Enables remote control using Wi-Fi/Bluetooth | https://en.wikipedia.org/wiki/Wireless_communication |
| 6 | Computer Vision | Used for image/video processing in surveillance systems | https://en.wikipedia.org/wiki/Computer_vision |

---
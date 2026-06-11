# Hardware Specifications

| Component | Details |
|-----------|----------|
| Chassis | Acrylic Chassis |
| Controller | ESP32 Microcontroller |
| Camera Module | ESP32-CAM |
| Drive System | 4WD Differential Drive |
| Drive Motors | 4 × 150 RPM Dual Shaft BO Motors |
| Motor Driver | L298N Motor Driver |
| Battery | 14.7V Lithium-Ion Battery |
| Buck Converters | 3 × DC-DC Buck Converters |
| Ultrasonic Sensor | HC-SR04 Ultrasonic Sensor |
| Pan-Tilt Mechanism | 3D Printed PLA |
| Pan-Tilt Servos | 2 × SG90 Servo Motors |
| Robotic Arm Structure | Acrylic Robotic Arm |
| Arm Servos | 3 × MG90S Servo Motors |
| Gripper Servo | 1 × SG90 Servo Motor |
| Wheels | 4 × Rubber Wheels |

---

# System Specifications

| Parameter | Value |
|------------|---------|
| Bot Type | Army Surveillance & Utility Bot with Robotic Arm |
| Weight | Approximately 2.3 kg |
| Power Source | 14.7V Lithium-Ion Battery |
| Control Method | Wi-Fi Remote Control |
| Video Streaming | ESP32-CAM Live Streaming |
| Obstacle Detection | Ultrasonic Sensor |
| Camera Movement | 2-Axis Pan-Tilt Mechanism |
| Robotic Arm Degrees of Motion | 4 Servo-Controlled Joints |
| Mobility | 4-Wheel Drive |
| Drive Motors | 4 × 150 RPM BO Motors |
| Chassis Material | Acrylic |
| Arm Material | Acrylic |
| Pan-Tilt Material | 3D Printed PLA |
| Maximum Theoretical Speed | 0.51 m/s |

---

# Motor Selection

## Selected Motor

**Motor Type:** 150 RPM Dual Shaft Straight Plastic Gear BO Motor

**Quantity:** 4

**Drive Configuration:** Four-Wheel Drive (4WD)

### Motor Specifications

| Parameter | Value |
|------------|---------|
| Motor Type | BO DC Geared Motor |
| Rated Speed | 150 RPM |
| Operating Voltage | 3V–12V DC |
| Quantity | 4 |
| Drive Configuration | 4WD |
| Wheel Diameter | 65 mm |
| Gearbox Type | Plastic Gear Reduction |

### Speed Calculation

Wheel Diameter:

d = 0.065 m

Wheel Circumference:

C = π × d

C = 3.1416 × 0.065

C = 0.204 m

Linear Speed:

V = (RPM × C) / 60

V = (150 × 0.204) / 60

V = 0.51 m/s

Therefore:

**Maximum Theoretical Speed ≈ 0.51 m/s**

### Motor Selection Justification

- Provides sufficient torque for a 2.3 kg bot.
- Suitable speed for surveillance operations.
- Low power consumption.
- Easy integration with L298N motor driver.
- Cost-effective and readily available.
- Improves stability through 4WD operation.

---

# Component Selection Justification

## ESP32 Microcontroller

Provides wireless communication, processing capability, and control of all sensors, motors, and robotic arm functions.

## ESP32-CAM

Captures and streams live video for surveillance and monitoring operations.

## Acrylic Chassis

Lightweight, inexpensive, easy to fabricate, and strong enough to support all electronic and mechanical components.

## 150 RPM BO Motors

Provide sufficient torque and speed for smooth movement of the bot while maintaining low power consumption.

## L298N Motor Driver

Enables bidirectional control of the drive motors and interfaces easily with the ESP32.

## 14.7V Lithium-Ion Battery

Provides portable power with high energy density and rechargeable operation.

## Buck Converters

Efficiently regulate voltage for ESP32, servos, and sensors while minimizing power loss.

## Ultrasonic Sensor

Measures distance and detects obstacles to improve operational safety.

## 3D Printed Pan-Tilt Mechanism

Allows flexible camera positioning for wider surveillance coverage.

## SG90 Servo Motors

Provide precise angular control for camera movement and gripper operation.

## MG90S Servo Motors

Deliver higher torque required for lifting and manipulating objects with the robotic arm.

## Acrylic Robotic Arm

Offers a lightweight and cost-effective structure for pick-and-place operations and remote object handling.

## Rubber Wheels

Provide traction, stability, and smooth movement on indoor and outdoor surfaces.

---

# Conclusion

The selected hardware components provide an effective balance between surveillance capability, robotic manipulation, mobility, and power efficiency. The ESP32 and ESP32-CAM enable wireless monitoring and control, while the acrylic robotic arm and pan-tilt mechanism enhance the system's functionality. The 14.7V lithium-ion battery, 150 RPM BO motors, L298N motor driver, ultrasonic sensor, and voltage regulation system ensure reliable operation.

The Army Surveillance & Utility Bot with Robotic Arm is capable of real-time surveillance, wireless navigation, obstacle detection, live video streaming, and remote object manipulation, making it a practical and cost-effective solution for hazardous and restricted environments.
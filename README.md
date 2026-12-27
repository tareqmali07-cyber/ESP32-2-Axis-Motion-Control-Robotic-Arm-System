# 🏎️ ESP32 2-Axis Motion Control Robotic Arm System

An embedded dual-actuator motion control system built on the **ESP32 Dev Module**. The system processes real-time 2-axis analog joystick inputs, mapping the X-axis to a servo angle (0° to 180°) and the Y-axis to stepper motor rotation (about one revolution each way) through a ULN2003 driver. Step timing uses `micros()` instead of delays, and a 16x2 I2C LCD shows the live servo angle and step count. The current build is a bench prototype of the two axes.

## 🎬 Project Demo

![System Demo](schematics/demo.gif)

---

## 📌 Features

* **Servo Control (X-Axis)**: 0°–180° positioning on GPIO 26. Changes of 1° or less are ignored to reduce jitter.
* **Non-Blocking Stepper Sequence (Y-Axis)**: Direct phase control for 28BYJ-48 stepper motor (GPIOs 13, 12, 14, 27) with a limit of ±4096 half-steps, about one full rotation each way.
* **Coil Power Saving**: The stepper coils are switched off when the joystick is centered.
* **Separate Motor Supply**: An external 5V rail with a common ground helps prevent ESP32 brownout resets.
* **Live LCD Readout**: Servo angle and stepper step count, updated every 50 ms.

---

## 🛠️ Hardware Requirements

| Component | Quantity | Description / Specification |
| --- | --- | --- |
| **ESP32 DevKit V1** | 1 | 32-bit Microcontroller Board (30-pin) |
| **2-Axis Joystick Module** | 1 | Dual Potentiometer Thumbstick Input |
| **Servo Motor** | 1 | SG90 Micro Servo / MG996R |
| **Stepper Motor** | 1 | 28BYJ-48 5V Stepper Motor |
| **Stepper Driver** | 1 | ULN2003 Darlington Transistor Array Driver Board |
| **16x2 LCD Display** | 1 | HD44780 LCD with PCF8574 I2C Backpack |
| **External Power Supply** | 1 | 5V / 2A DC Regulated Power Supply |
| **Breadboard & Jumpers** | — | Circuit Connections & Power Lines |

---

## 🔌 Circuit Pinout Connections

### **1. 2-Axis Joystick Input**
* **VRx (Servo Control)** → ESP32 **`GPIO 34`** *(ADC1_CH6)*
* **VRy (Stepper Control)** → ESP32 **`GPIO 35`** *(ADC1_CH7)*
* **VCC** → ESP32 **`3.3V`** *(Regulated Analog Reference)*
* **GND** → ESP32 **`GND`**

### **2. Actuator Subsystem (External 5V Required)**
* **Servo Signal (Yellow/Orange)** → ESP32 **`GPIO 26`** *(PWM Channel)*
* **Stepper Driver IN1** → ESP32 **`GPIO 13`**
* **Stepper Driver IN2** → ESP32 **`GPIO 12`**
* **Stepper Driver IN3** → ESP32 **`GPIO 14`**
* **Stepper Driver IN4** → ESP32 **`GPIO 27`**
* **Actuator VCC (+)** → External Power Supply **`+5V`**
* **Actuator GND (-)** → External Power Supply **`GND`** & ESP32 **`GND`** *(Common Ground)*

### **3. 16x2 I2C LCD Module**
* **VCC** → ESP32 **`5V` / `VIN`**
* **GND** → ESP32 **`GND`**
* **SDA** → ESP32 **`GPIO 21`** *(Hardware I2C SDA)*
* **SCL** → ESP32 **`GPIO 22`** *(Hardware I2C SCL)*

---

## 📐 Circuit Diagrams & Setup

> The wiring diagrams are illustrations. If a diagram and the pinout list differ, follow the pinout list and the code.

> Power the joystick from 3.3V, as listed above. The diagrams show 5V, which can damage the ESP32 analog inputs.

| 2D Schematic Diagram | 2D Circuit View | Real Hardware Setup |
| :---: | :---: | :---: |
| ![Circuit Schematic](schematics/circuit_diagram.png) | ![Circuit Image](schematics/circuit_image.png) | ![Real Setup](schematics/circuit_real.jpg) |

* 📄 Download Bill of Materials: [components.csv](schematics/components.csv)

---

## 📂 Project Structure

```text
ESP32 2-Axis Robotic Arm/
├── .gitignore
├── README.md
├── main/
│   └── main.ino
└── schematics/
    ├── circuit_diagram.png
    ├── circuit_image.png
    ├── circuit_real.jpg
    ├── components.csv
    └── demo.gif

```

---

## 🚀 How to Run & Setup

1. **Hardware Connections**: Wire the components according to the pinout section. Ensure common GND between ESP32 and external 5V power supply.
2. **Setup Arduino IDE**:
* Open Arduino IDE and confirm ESP32 board support is installed (`Tools > Board > Boards Manager`).
* Install **`LiquidCrystal_I2C`** by Frank de Brabander and **`ESP32Servo`** by Kevin Harrington via `Tools > Manage Libraries`.


3. **Upload Code**:
* Open `main/main.ino` in Arduino IDE.
* Select **ESP32 Dev Module** under `Tools > Board > ESP32 Arduino`.
* Set Upload Speed to `115200` and select your COM Port.
* Click the **Upload** button.

---

## 💻 Source Code

The full sketch is in [`main/main.ino`](main/main.ino).

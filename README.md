# Bidirectional Servo Motor Speed and Direction Control with LCD Display

An Arduino-based embedded system that provides precise bidirectional control of a servo motor using a potentiometer and push buttons. The system displays the current servo angle and rotation direction in real time on a 16×2 I2C LCD, making it suitable for learning embedded systems, robotics, and automation concepts.

---

## 📌 Features

- 🎛️ Control servo angle using a 10kΩ potentiometer
- 🔄 Bidirectional rotation using Forward and Reverse push buttons
- 📟 Real-time display of servo angle and direction on a 16×2 I2C LCD
- ⚡ Smooth PWM-based servo control
- 🔌 Easy-to-build Arduino hardware interface
- 🤖 Suitable for robotics and automation applications

---

## 🛠️ Hardware Components

- Arduino Uno
- Servo Motor (SG90 or equivalent)
- 10kΩ Potentiometer
- 2 Push Buttons
- 16×2 I2C LCD Display
- Breadboard
- Jumper Wires
- USB Cable / External Power Supply

---

## 💻 Software Requirements

- Arduino IDE
- Servo Library
- LiquidCrystal_I2C Library

---

## ⚙️ Working Principle

1. The Arduino reads the analog value from the potentiometer.
2. The analog value is mapped to the servo angle (0°–180°).
3. Two push buttons determine the rotation direction:
   - Forward
   - Reverse
4. The Arduino generates PWM signals to move the servo smoothly.
5. The LCD continuously displays:
   - Current Direction
   - Servo Angle

---


## 🚀 How to Run

1. Install Arduino IDE.
2. Install the required libraries:
   - Servo
   - LiquidCrystal_I2C
3. Connect the hardware as per the circuit diagram.
4. Upload the Arduino sketch.
5. Rotate the potentiometer to change the servo angle.
6. Press the Forward or Reverse button to change the direction.
7. Observe the angle and direction on the LCD.

---

## 📸 Project Demonstration


- Circuit Diagram
- Hardware Setup
- LCD Output
- Servo in Forward Direction
- Servo in Reverse Direction

---

## 🎯 Applications

- Robotics
- Industrial Automation
- Camera Pan-Tilt Systems
- Robotic Arm Control
- Educational Embedded Systems
- Position Control Systems


## 🧠 Concepts Used

- Embedded Systems
- Arduino Programming
- PWM (Pulse Width Modulation)
- Servo Motor Control
- Analog-to-Digital Conversion (ADC)
- Digital Input Handling
- I2C Communication
- Hardware Interfacing

## 📜 License

This project is intended for educational and learning purposes.

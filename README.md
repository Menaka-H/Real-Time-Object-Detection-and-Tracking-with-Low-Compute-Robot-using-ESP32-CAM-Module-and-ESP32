# Real-Time-Object-Detection-and-Tracking-with-Low-Compute-Robot-using-ESP32-CAM-Module-and-ESP32
Real-Time Object Detection and Tracking Using ESP32-CAM & ESP32
<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/1bae5cc8-01ae-40ec-9dd7-5f8ac2f65177" />
<img width="1362" height="1085" alt="image" src="https://github.com/user-attachments/assets/9586eaa5-ce8c-424e-b4da-1270f5a8e553" />


📌 Project Overview

This project demonstrates a low-cost, low-compute robotic vision system capable of real-time object detection and tracking using the ESP32-CAM module and ESP32 microcontroller.
It is designed for edge AI applications, where cloud dependency is avoided, making the system fast, secure, and energy efficient.

The solution is ideal for autonomous robots, surveillance systems, and educational robotics, where affordability and efficiency are critical.

Key Features:

1. Real-Time Object Detection

* Captures live video using the ESP32-CAM

* Detects objects directly on-device without cloud processing

* Low latency suitable for real-time robotic movement

2. Object Tracking

* Tracks detected objects across frames

* Provides object position data (X, Y coordinates)

* Enables robot navigation and follow-me behavior

3. Low Compute & Power Efficient

* Optimized for ESP32’s limited RAM and CPU

* Uses lightweight ML models suitable for embedded systems

* Ideal for battery-powered robots

1.Uses TinyML / TensorFlow Lite Micro

2.Quantized models (INT8) to reduce memory usage

3.Pre-trained object detection models optimized for microcontrollers

4.Runs fully on-device (no internet required)

Why TinyML?

1.Minimal memory footprint

2.Fast inference on microcontrollers

3.Suitable for real-time edge AI applications



The detected object information is sent to the ESP32 controller, which:

1.Controls motors and movement

2.Enables autonomous navigation

3.Adjusts direction based on object position

4.Supports obstacle detection and tracking


🛠️ Hardware Components

1.ESP32-CAM Module

2.ESP32 Development Board

3.Motor Driver (L298N / L293D)

4.DC Motors / Servo Motors

5.Robot Chassis

6.Battery Pack


💻 Software Stack

1.Arduino IDE / PlatformIO

2.ESP32 Camera Libraries

3.TensorFlow Lite for Microcontrollers

4.Embedded C / C++

5.Serial / Wi-Fi communication

🌍 Real-World Applications

🤖 Autonomous mobile robots

🎥 Low-cost surveillance robots

🚧 Obstacle detection systems

📦 Smart delivery robots

🎓 Academic & research projects


📈 Advantages of This Project

1.Extremely low-cost AI vision system

2.No cloud dependency → better privacy

3.Runs on resource-constrained hardware

4.Scalable to other TinyML vision tasks

5.Industry-relevant Edge AI + Robotics project

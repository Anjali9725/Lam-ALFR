# Advanced Line Follower Robot (ALFR)

This repository contains the autonomous navigation firmware for the Advanced Line Follower Robot (ALFR), developed for the Lam Research Challenge 2025: Hardware Hustle. 

The ALFR acts as the logic carrier and trigger mechanism for a smart arena. It is fully autonomous, utilizing a custom PID control loop to track a predefined path while seamlessly interacting with dynamic obstacles and sequential arena checkpoints.

## ⚙️ Core Capabilities & Algorithms

* **Custom PID Control Architecture:** Implements a highly tuned PID loop where proportional (Kp) and derivative (Kd) gains are dynamically scheduled; they are halved during straight-line tracking to maintain stability and run at full capacity for aggressive cornering.
* **Derivative Smoothing & Integral Windup:** Utilizes a low-pass filter (alpha = 0.9) on the derivative term to prevent motor jitter caused by sensor noise. The integral term is strictly constrained between -200.0 and 200.0 to prevent overshoot.
* **Dynamic Sensor Calibration:** Executes a 400-cycle calibration sequence at startup to calculate min/max reflectance values. This dynamically establishes thresholds based on ambient lighting conditions.
* **Weighted Average Positioning:** Processes an 8-channel analog line sensor array by assigning spatial weights from -3.5 (left) to +3.5 (right). This translates binary array triggers into a continuous float position error for precise trajectory tracking.
* **Real-Time Obstacle Handling:** Integrates an ultrasonic sensor with a strict "stop-and-wait" logic loop. If an obstacle breaches the 20 cm threshold, the robot halts completely and resumes navigation only once a teleoperated unit clears the path.
* **Directional Lost Line Recovery:** A failsafe state machine that detects when the line is lost and forces the robot to pivot in the direction of its last known error until the trajectory is reacquired.

## 🛠️ Hardware Stack

* **Microcontroller:** Arduino Nano (ATmega328P)
* **Line Sensing:** Smart Elex RLS-08 Analog & Digital Line Sensor Array
* **Obstacle Sensing:** HC-SR04 Ultrasonic Sensor
* **Motor Driver:** L298N Dual Motor Driver Module
* **Actuators:** N20 Micro Metal Gear Motors (600 RPM)
* **Power Management:** 12V to 5V Buck Converter for logic isolation
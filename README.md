# 🚆 Automated Train Obstacle Detection and Response Using Embedded System

## 📌 Project Overview

The **Automated Train Obstacle Detection and Response System** is a low-cost embedded systems and IoT prototype designed to prevent railway track collisions. 

Using an **HC-SR04 ultrasonic sensor**, **Arduino Uno**, **relay module**, and an **ESP32-CAM**, the system detects obstacles ahead of a moving train within a **20 cm threshold**, cuts motor power in **45–65 milliseconds** (averaging 52 ms), sounds an operator alert buzzer, and streams live WiFi video for human-in-the-loop verification.

## 🎯 Objectives

* **Real-Time Obstacle Detection:** Detect objects on railway tracks within 20 cm using ultrasonic distance measurement.
* **Rapid Emergency Response:** Automatically cut power to the train motor within milliseconds via a relay module.
* **Human-in-the-Loop Verification:** Stream live video via ESP32-CAM over WiFi so a remote operator can confirm genuine hazards versus false alarms.
* **Cost-Effective Safety:** Build a reliable proof-of-concept prototype at ~85% lower cost (~₹3,000–₹3,500) than commercial railway safety sensors.

## 🛠️ Hardware Components

| S.No | Component | Purpose |
|---|---|---|
| 1 | **Arduino Uno** | Processes ultrasonic sensor data (100 readings/sec) and controls outputs |
| 2 | **HC-SR04 Ultrasonic Sensor** | Emits 40 kHz pulses to measure distance to track obstacles |
| 3 | **5V Relay Module** | Isolates circuits and cuts high-power motor supply during an emergency stop |
| 4 | **DC Motor (Toy Train)** | Simulates train propulsion on a 2-meter test track |
| 5 | **5V Buzzer** | Generates an immediate audio warning upon obstacle detection |
| 6 | **ESP32-CAM** | Streams live JPEG video (1024×768 at 8–10 fps) over WiFi to the operator |
| 7 | **Power Supply & Wires** | Provides 5V power (separate 5V supply for ESP32-CAM with common ground) |

## 💻 Software Requirements

* **Arduino IDE**
* **Embedded C/C++**
* **ESP32 Board Package** (for programming the ESP32-CAM)
* **Standard Arduino Libraries** (`pulseIn`, GPIO control)

## ⚙️ Working Principle

1. **Sensing (Stage 1):** The front-mounted HC-SR04 sensor emits 40 kHz sound pulses every 10 ms and calculates obstacle distance using:
   \[\text{Distance (cm)} = \frac{\text{Echo Duration (µs)} \times 0.034}{2}\]

2. **Decision Logic (Stage 2):** The Arduino Uno samples distance 100 times per second. Using a 2-reading debounce check (within 20 ms) to filter noise, if distance `< 20 cm`, an obstacle is confirmed.
3. **Response & Visual Check (Stage 3):** 
   * The relay opens the motor circuit to halt the train immediately.
   * The buzzer sounds an alarm.
   * The remote operator checks the live **ESP32-CAM** feed to verify whether the stop is caused by a real hazard (debris, animals, landslides) or a false alarm before resetting the system.

## 🔌 Pin Connections

### Arduino Uno Connections

| Component | Pin | Arduino Uno Pin |
|---|---|---|
| **HC-SR04 Ultrasonic** | VCC / GND | 5V / GND |
| **HC-SR04 Ultrasonic** | TRIG / ECHO | Digital Pin 8 / Digital Pin 9 |
| **5V Relay Module** | VCC / GND | 5V / GND |
| **5V Relay Module** | IN | Digital Pin 10 |
| **5V Buzzer** | Positive (+) / Negative (-) | Digital Pin 11 / GND |

*(Note: The **ESP32-CAM** is powered by an independent 5V source to prevent voltage drops and shares a common GND with the Arduino Uno.)*

## 📂 Project Structure

```text
automated-train-obstacle-detection/
├── README.md
├── firmware/
│   ├── arduino_obstacle_control.ino
│   └── esp32_cam_stream.ino
├── docs/
│   └── Automated_Train_Obstacle_Detection_Report.docx
└── images/
    ├── system_architecture.png
    ├── hardware_prototype.jpg
    └── esp32_cam_output.jpg
```

## 📊 Experimental Results

Tested on a 2-meter track at a prototype speed of 10 cm/s:
* **Detection Accuracy:** **100%** at 10 cm, **99%** at 15 cm, and **98%** at 20 cm.
* **Response Time:** **45–65 ms** (52 ms average) from detection to motor power cutoff.
* **Stopping Distance:** **0.5–0.65 cm** after obstacle detection.
* **Video Feed:** 1024×768 resolution at 8–10 fps (~2–3 s latency within 20 m WiFi range).

## 🔮 Future Enhancements

* Add **LiDAR or Radar sensors** to extend detection range (50+ meters) for high-speed trains and rainy weather.
* Implement **sensor redundancy** to eliminate single points of failure.
* Add **IR LEDs** to the ESP32-CAM for night-vision track monitoring.
* Integrate a **watchdog timer** for automatic WiFi reconnection.

## 👨‍💻 Authors & Affiliation

**Department of Electronics and Communication Engineering & Department of Information Technology**  
*Kalasalingam Academy of Research and Education (KARE), Krishnankovil, Virudhunagar, Tamil Nadu, India*

* **S. P. Balakannan** (Dept. of Information Technology)
* **M. Sathwik** (Dept. of ECE – `9923005029`)
* **B. Rajesh** (Dept. of ECE – `9923005010`)
* **G. Bharath Kumar** (Dept. of ECE – `9923005016`)
* **S. B. V. V. Nagendra** (Dept. of ECE – `9923005126`)

## 📜 License

This project is developed for academic and educational purposes. Please credit the authors if you reference or build upon this work.

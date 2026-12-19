# GSM-Based Vehicle Anti-Theft System

## Project Overview
A smart vehicle security system designed to detect unauthorized physical activity using a vibration sensor and notify the vehicle owner through SMS alerts using a GSM module.
## System Architecture

![GSM System Architecture](GSM_System_Architecture.png)

## Problem Statement
Vehicle theft and unauthorized access are major security concerns. This project aims to provide an alert mechanism that detects suspicious vibrations and immediately informs the vehicle owner.

## Objectives
- Detect suspicious vibration near the vehicle.
- Process sensor signals using an Arduino microcontroller.
- Send SMS notifications to the vehicle owner through a GSM module.
- Display system status using an LCD.

## Technologies and Components
- **Microcontroller:** Arduino UNO
- **Sensor:** SW-420 Vibration Sensor
- **Communication:** GSM Module (SIM900 series)
- **Display:** 16×2 LCD
- **Programming Language:** Embedded C/C++
- **Simulation:** Proteus

## Working Principle
1. The vibration sensor monitors the vehicle for suspicious activity.
2. When vibration is detected, the sensor sends a signal to the Arduino.
3. The Arduino processes the signal.
4. The GSM module sends an SMS alert to the registered vehicle owner's mobile number.
5. The LCD displays the system status.

## Key Features
- Vibration-based intrusion detection.
- SMS alert notification.
- Arduino-based monitoring.
- LCD status display.

## Reported Project Results
The associated research paper reports:
- Detection accuracy: 94%
- False alarm rate: 4%
- SMS alert delivery time: approximately 5–7 seconds.

These are results reported in the project paper.

## Project Documentation
[View Project Report](GSM_Project_Report.pdf)


## Research Publication

**Paper Title:** GSM Based Vehicle Anti-Theft Device Using Vibration Sensor And Arduino

**Publication Platform:** IEEE Xplore

**IEEE Xplore Link:** https://ieeexplore.ieee.org/document/11031878


## Project Status
Project documentation uploaded. Arduino source code and simulation files are not currently included in this repository.

---
**Project:** GSM-Based Vehicle Anti-Theft System  
**Domain:** Embedded Systems | IoT | Vehicle Security

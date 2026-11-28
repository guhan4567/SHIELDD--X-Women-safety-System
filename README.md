# SHIELDD--X-Women-safety-System
An ESP32-based smart women safety system featuring gesture, touch, and sound-triggered emergency alerts, heart-rate monitoring, GPS location tracking, and real-time safety status monitoring.
Project Overview

SHIELD-X is an ESP32-based IoT women safety system designed to improve personal security through multiple emergency activation methods. The system uses gesture detection, touch activation, and sound detection to identify emergency situations and initiate an SOS alert.

Key Features

- Gesture Detection: Detects emergency gestures using MPU6050.
- Touch Activation: Allows manual emergency activation.
- Sound Detection: Identifies emergency sounds or screams.
- Heart Rate Monitoring: Monitors heart rate to identify potential distress.
- GPS Tracking: Provides location information during emergencies.
- SOS Alert: Activates emergency notification mode.
- Live Dashboard: Displays heart rate, sound level, touch status, GPS information, and system status.
- Manual SOS: Provides an option to activate emergency mode manually.

Hardware Components

- ESP32 Development Board
- MPU6050 Accelerometer and Gyroscope
- Touch Sensor
- Sound Sensor
- Heart Rate Sensor
- GPS Module
- GSM Module (if used for SMS alerts)
- Buzzer
- Breadboard and Jumper Wires

Software and Technologies

- Arduino IDE
- Embedded C / C++
- ESP32
- IoT
- HTML, CSS and JavaScript (Dashboard)

Working Principle

The system continuously monitors sensor inputs. Emergency activation can happen through gesture, touch, or sound detection. Heart-rate readings provide additional monitoring information. When an emergency is triggered, the system enters SOS mode and can provide the user's location for emergency assistance.

System Status

- ARMED – System is monitoring.
- SOS ACTIVE – Emergency mode activated.
- RESET – Returns the system to monitoring mode.

Project Objective

To develop an affordable, smart, and reliable IoT-based women safety solution that provides multiple emergency activation methods and location-based assistance.

Future Enhancements

- Mobile application integration.
- Cloud-based emergency notifications.
- Trusted contact management.
- Improved emergency detection using AI.
- Battery optimization and compact wearable design.

Project Category

IoT | Embedded Systems | Women Safety | ESP32 | Smart Security

Project Name: SHIELD-X
Domain: Embedded Systems and Internet of Things (IoT)

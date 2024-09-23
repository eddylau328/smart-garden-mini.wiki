# Smart Garden Mini
Smart Garden Mini is an automated plant care system designed to keep your home plants healthy with minimal effort. This project focuses on building a smart, self-watering system that ensures plants receive the right amount of water based on real-time soil moisture data.

By integrating an Arduino-based embedded system with a cloud-connected server using MQTT (Message Queuing Telemetry Transport), Smart Garden Mini provides reliable plant care that can be remotely monitored and controlled.

# Key Features
- Automatic Watering: Monitors soil moisture levels and automatically waters plants when necessary.
- Arduino-Based System: The core of the system uses an Arduino to interface with sensors and control the watering mechanism.
- MQTT Connectivity: Uses the lightweight MQTT protocol to establish communication between the Arduino device and the server, allowing for remote monitoring and control.
- Scalable: Suitable for a small home garden or a larger indoor setup with multiple plants.

# Project Components
1. Arduino Microcontroller: Handles sensor input and controls the water pump.
2. Soil Moisture Sensor: Continuously checks the moisture level of the soil to trigger watering.
3. Water Pump and Reservoir: Supplies water to the plants when moisture levels are low.
4. MQTT Communication: Facilitates communication between the embedded device and a cloud-based server for data logging, monitoring, and remote control.
5. Power Supply: Keeps the system running continuously.

# Goals
- Provide an efficient, user-friendly solution for plant care.
- Use minimal resources with a reliable and lightweight communication protocol (MQTT).
- Ensure remote access to plant status and watering schedules.

# How It Works
1. Sensor Data: The soil moisture sensor reads the soil's moisture levels in real-time.
2. Arduino Processing: The Arduino processes the sensor data and determines whether the plant needs watering.
3. Watering Mechanism: If the soil is too dry, the Arduino triggers the water pump to hydrate the plants.
4. MQTT Communication: The moisture data and watering activity are transmitted to a remote server via MQTT, allowing users to monitor plant conditions from anywhere.

# Getting Started
Ready to build your own Smart Garden Mini? Head over to the [Setup Guide](https://github.com/eddylau328/smart-garden-mini/wiki/_new#) for instructions on hardware assembly and software installation.
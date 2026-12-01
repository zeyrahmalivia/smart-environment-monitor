# Smart Environment Monitor

## Project Overview
Smart Environment Monitor is an IoT-based system designed to monitor environmental temperature and humidity using an ESP32 microcontroller and a DHT11 sensor. Sensor data is processed and displayed through a real-time web dashboard.

## Key Features
- Real-time temperature and humidity monitoring
- Wireless communication using Wi-Fi Access Point
- ESP32-based web server
- JSON-based data transmission
- Real-time temperature visualization
- Automatic high-temperature warning
- Offline monitoring through a local network

## Technologies Used
| Technology | Purpose |
|---|---|
| ESP32 | Microcontroller |
| DHT11 | Temperature and humidity sensor |
| C++ | Embedded programming |
| Arduino IDE | Firmware development |
| HTML & CSS | Web interface design |
| JavaScript | Dynamic data visualization |
| JSON | Data exchange |

## System Workflow
1. DHT11 collects temperature and humidity data.
2. ESP32 processes the sensor readings.
3. The web server provides data in JSON format.
4. The dashboard updates sensor readings every two seconds.
5. A warning is displayed when the temperature reaches 40°C.

## Project Results
The system successfully displayed temperature and humidity readings through a local Wi-Fi network without requiring manual page refresh.

## Documentation
[View Project Report](docs/SMART ENVIRONMENT MONITOR.pdf)

## Project Information
- University: Universitas Brawijaya
- Program: Computer Engineering
- Course: Microprocessors and Microcontrollers
- Type: Academic Team Project

# FOSSCell-Inductions
For inductions
# ESP32 Smart Induction Cooker

## 1. Project Overview

This project implements a phone‑controlled smart induction cooker simulation using the ESP32.

The ESP32 Smart Induction Cooker uses Wi‑Fi and a web interface to control power, heating levels and daily schedules.

The ESP32 Smart Induction Cooker also demonstrates temperature control and safety mechanisms.

## 2. Features

- Wireless power ON/OFF

- Five heating levels

- Phone‑based web interface

- Daily automatic scheduling

- Automatic temperature control

- Maximum operating time

- Overheating protection

- Emergency. Fault reset

## 3. Hardware Components

- ESP32 DevKit V1

- Seven LEDs

- Seven 220‑ohm resistors

- Breadboard

- Jumper wires

- DS18B20 temperature sensor (

- 4.7k‑ohm pull‑up resistor (optional)

## 4. Software Requirements

- Arduino IDE

- ESP32 board package

- Wokwi simulator

- Web browser

## 5. Circuit Connections

Power LED: GPIO 18

Heating LEDs: GPIO 19, 21, 22, 23 and 25

Fault LED: GPIO 26

Temperature sensor: GPIO 27

All LED cathodes connect to GND through their circuit connections.

## 6. Working Principle

The ESP32 connects to a Wi‑Fi network. Starts an HTTP web server.

The phone accesses the ESP32 through its IP address.

The web interface sends HTTP requests to control the induction cooker simulation.

The ESP32 processes the requests. Updates the LED outputs.

An NTP server provides the time for daily scheduling.

Temperature logic automatically changes the heating level.

Safety logic shuts down the simulated induction cooker if the operating time or temperature exceeds the configured limits.

## 7. How to Run

1. Open smart_cooker.ino in Arduino IDE.

2. Enter your Wi‑Fi SSID and password.

3. Select ESP32 Dev Module.

4. Upload the code to the ESP32.

5. Open Serial Monitor at 115200 baud.

6. Find the displayed IP address.

7. Open that address in a phone browser.

8. Test the controls.

## 8. Safety Features

- Maximum ON time: 30 minutes.

- Overtemperature limit: 95 degrees C.

- Emergency stop.

- Fault reset after cooling.

## 9. Simulation

The temperature is simulated in software for the prototype.

LEDs represent smart induction cooker power and heating levels.

The project does not connect to an induction cookers mains or internal circuitry.

## 10. Future Improvements

- Physical temperature sensor

- schedules

- Multiple daily schedules

- Temperature graphs

- User authentication

- Mobile application

- Advanced PID temperature control

## 11.

The ESP32 Smart Induction Cooker demonstrates how embedded systems, Wi‑Fi communication, real‑time scheduling and sensor‑based control can be combined to create an appliance simulation.

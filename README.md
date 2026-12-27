## Components Required
- Arduino Uno / Nano
- HC-SR04 Ultrasonic Sensor
- SG90 Servo Motor
- Jumper wires & breadboard

## Pin Connections
- **HC-SR04:** VCC -> 5V, GND -> GND, Trig -> D9, Echo -> D10
- **SG90 Servo:** VCC -> 5V, GND -> GND, Signal -> D11

## How It Works
1. The SG90 servo sweeps across angles (e.g., 15° to 165°).
2. At each step, the HC-SR04 sends an ultrasonic pulse and measures echo time.
3. Distance is calculated and sent over Serial for radar plotting.
# Arduino-Based-Radar-System
An Arduino-based radar system using HC-SR04 ultrasonic sensor and SG90 servo motor for object detection and distance measurement.

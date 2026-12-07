#Smart Ferris Wheel using Arduino

The "Smart Ferris Wheel using Arduino" is a sensor-based automation project designed to demonstrate the working of a smart amusement ride. It uses an Arduino Uno, an ultrasonic sensor, and two MG996R servo motors to control the rotation of a Ferris Wheel.

The ultrasonic sensor detects objects within a predefined distance. When an object is detected within the range of 2–15 cm, the Arduino activates both servo motors, causing the Ferris Wheel to rotate. When the object moves out of the detection range, the motors automatically stop.

This project demonstrates the practical application of embedded systems, ultrasonic sensing, motor control, and automation.

#Components Required
##
__________________________________________
|   Component               |   Quantity  |
|___________________________|_____________|
| Arduino Uno               | 1           |
| MG996R Servo Motors       | 2           |
| HC-SR04 Ultrasonic Sensor | 1           |
| Buck Converter            | 1           |
| 12V, 2A Power Adapter     | 2           |
| Jumper Wires              | As required |
-------------------------------------------
##
#Working of the Project

1. Power Supply: The two 12V, 2A adapters provide power to the system. The buck converter steps down the voltage to a suitable level for powering the servo motors.

2. Object Detection: The HC-SR04 ultrasonic sensor continuously measures the distance of an object placed in front of it.

3. Distance Processing: The sensor sends distance readings to the Arduino Uno through its trigger and echo pins.

4. Automatic Activation: When an object is detected within the predefined range of 2–15 cm, the Arduino sends control signals to both MG996R servo motors.

5. Ferris Wheel Rotation: Both servo motors start rotating, making the Ferris Wheel move.

6. Automatic Stop: When the object moves beyond the detection range or is no longer detected, the Arduino sends stop signals to both servo motors.

The process repeats continuously, allowing the Ferris Wheel to operate automatically based on object detection.

# Project Objective

To develop an automated Ferris Wheel model that demonstrates the integration of microcontrollers, sensors, servo motors, and power management systems in a real-world-inspired robotics application.

# Applications

- Robotics and automation demonstrations.
- STEM and ATL laboratory activities.
- Sensor-based amusement ride models.
- Learning embedded systems and motor control.

---

Project Name: Smart Ferris Wheel using Arduino  
Microcontroller: Arduino Uno  
Programming Language: C++  
Development Environment: Arduino IDE

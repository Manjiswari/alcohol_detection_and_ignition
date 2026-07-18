# Alcohol Detection and Ignition Control System

## Overview

The Alcohol Detection and Ignition Control System is an IoT-based embedded project designed to improve road safety by preventing vehicle operation when alcohol is detected. The system uses an MQ-3 alcohol sensor to measure the driver's breath alcohol level. If the detected alcohol concentration exceeds a predefined threshold, the vehicle's ignition system remains disabled, preventing the engine from starting. This project demonstrates the integration of sensors, microcontrollers, and embedded systems to develop a practical real-world safety solution.

---

## Features

- Detects alcohol using the MQ-3 alcohol sensor.
- Prevents vehicle ignition when alcohol is detected above the threshold.
- Displays system status on an LCD display.
- Provides visual and audio alerts using LEDs and a buzzer.
- Real-time monitoring using an Arduino microcontroller.
- Low-cost and reliable solution for improving road safety.

---

## Tech Stack

- **Microcontroller:** Arduino UNO
- **Sensor:** MQ-3 Alcohol Sensor
- **Display:** 16x2 LCD Display
- **Components:** Buzzer, LEDs, Relay Module
- **Programming Language:** Embedded C (Arduino IDE)

---

## Hardware Components

- Arduino UNO
- MQ-3 Alcohol Sensor
- 16x2 LCD Display
- Relay Module
- Buzzer
- LEDs
- Jumper Wires
- Breadboard
- Power Supply

---

## Working Principle

1. The MQ-3 sensor continuously monitors the driver's breath for alcohol.
2. The Arduino reads the sensor values and compares them with a predefined threshold.
3. If the alcohol level is below the threshold, the relay enables the vehicle ignition.
4. If the alcohol level exceeds the threshold:
   - The ignition is disabled.
   - A warning message is displayed on the LCD.
   - The buzzer and LED alert the user.
5. The system continues monitoring until a safe alcohol level is detected.

---

## Project Structure

```text
alcohol_detection_and_ignition/
│── Arduino_Code/
│── Circuit_Diagram/
│── Images/
│── Videos/
│── README.md
│── LICENSE
```

---

## Circuit Diagram

Add the circuit diagram in the `Circuit_Diagram/` folder and display it here.

```md
![Circuit Diagram](Circuit_Diagram/circuit.png)
```

---

## Project Demonstration

Add screenshots or photos of the hardware setup inside the `Images/` folder.

```md
![Hardware Setup](Images/setup.jpg)
```

---

## Applications

- Drunk driving prevention
- Vehicle safety systems
- Fleet management
- Smart transportation
- Automotive safety research

---

## Future Enhancements

- GPS location tracking
- GSM alert notifications
- Face recognition-based driver authentication
- Mobile application for monitoring
- Cloud-based data logging
- Integration with IoT platforms for remote monitoring

---

## Conclusion

This project demonstrates an effective and affordable solution for preventing drunk driving by integrating alcohol detection with vehicle ignition control. The system enhances road safety by automatically disabling the ignition when alcohol is detected beyond the safe limit, reducing the risk of alcohol-related accidents.

---

## License

This project is licensed under the MIT License.

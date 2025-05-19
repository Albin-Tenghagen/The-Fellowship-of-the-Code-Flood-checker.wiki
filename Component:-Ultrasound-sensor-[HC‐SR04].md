# "Ultrasonic Ranging Module [HC-SR04]"

***

## Short Description:
The HC-SR04 is a low-costing, non-contact distance sensor that uses ultrasonic sound waves to measure the distance to an object. It is ideal for precise, short-to-mid range measurements with a wide range of applications.

![image](https://github.com/user-attachments/assets/f1f1181f-7174-4c18-8769-75943ee2ba70)

Source: [handsontec.com](https://www.handsontec.com/dataspecs/HC-SR04-Ultrasonic.pdf)

![image](https://github.com/user-attachments/assets/9d10eaa5-d0c4-4ea3-aee7-bef1ddd6c063)

Source: [edn.com](https://www.edn.com/wp-content/uploads/2013/07/HC-SR04-datasheet-version-2.pdf)

## Example Applications:
* Water level monitoring (e.g. tanks, flood detection)
* Obstacle detection in robotics
* Parking assist systems
* Distance-triggered lighting or automation

## Features:
* Non-contact distance measurement using ultrasonic waves
* Measures from 2 cm to 400 cm with high accuracy
* Compatible with Arduino, Raspberry Pi, and other microcontrollers
* Simple 4-pin interface (TRIG, ECHO, VCC, GND)
* Real-time readings with microsecond resolution

## Pin Layout:
The HC-SR04 ultrasonic sensor has 4 pins:
* VCC
    * Provides power to the sensor’s internal circuitry.
    * Typically connected to the 5V pin on your microcontroller.
* GND
    * Ground reference for the circuit.
    * Connects to the GND pin on the microcontroller or power source.
* TRIG
    * Trigger input pin.
    * Send a 10 µs HIGH pulse to initiate a distance measurement.
* ECHO
    * Output pin.
    * Stays HIGH for a duration proportional to the time it takes for the ultrasonic pulse to bounce back.

| Pin Name      | Function                     | Typical Connection        |
|---------------|------------------------------|---------------------------|
| VCC           | Power supply input (5V)      | 5V on Arduino             |
| GND           | Ground Pin                   | GND on Arduino            |
| TRIG          | Trigger input (send 10 µs pulse) | Digital pin           |
| ECHO          | Echo output (pulse duration response) | Digital pin      |

![image](https://github.com/user-attachments/assets/4315a513-dbc1-44b7-9edc-8a2ec5aceda4)

Source: [handsontec.com](https://www.handsontec.com/dataspecs/HC-SR04-Ultrasonic.pdf)

## Specifications:

### Module specification:

| Electrical Parameters | Value |
|-----------------------|-------|
| Operating Voltage     | 3.3Vdc ~ 5Vdc |
| Quiescent Current     | <2mA  |
| Operating Current     | 15mA  |
| Operating Frequency   | 40KHz |
| Operating Range & Accuracy | 2cm ~ 400cm ( 1in ~ 13ft) ± 3mm |
| Sensitivity           | -65dB min |
| Sound Pressure        | 112dB |
| Effective Angle       | 15°   |
| Connector             | 4-pins header with 2.54mm pitch |
| Dimension             | 45mm  |

Source: [handsontec.com](https://www.handsontec.com/dataspecs/HC-SR04-Ultrasonic.pdf)
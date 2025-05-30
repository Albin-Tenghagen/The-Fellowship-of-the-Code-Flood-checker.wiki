# Component: Temperature & humidity sensor [DHT 11]
## Short Description
The DHT11 is a low-cost digital sensor that measures temperature and humidity. It uses a resistive humidity sensing element and an NTC thermistor, providing calibrated digital output through a single-wire interface. Compact and energy-efficient, it's ideal for basic environmental monitoring projects.
## Technical Specifications
| **Items**                  | **Conditions** | **Min** | **Norm** | **Max** | **Unit**     |
|---------------------------|----------------|---------|----------|---------|--------------|
| **VCC**                   | -              | 3.3     | -        | 5       | Volts        |
| **Measuring Current Supply** | -           | 1.3     | -        | 2.1     | mA           |
| **Average Current Supply**   | -           | 0.5     | -        | 1.1     | mA           |
| **Measuring Range**       | Humidity       | 20%     | -        | 90%     | RH           |
|                           | Temperature    | 0       | -        | 50      | °C           |
| **Accuracy**              | Humidity       | -       | -        | ±5%     | RH           |
|                           | Temperature    | -       | -        | ±2      | °C           |
| **Sensitivity**           | Humidity       | -       | -        | 1%      | RH           |
|                           | Temperature    | -       | -        | 1       | °C           |
| **Repeatability**         | Humidity       | -     | ±1%        | -       | RH           |
|                           | Temperature    | -      | ±1       | -       | °C           |
| **Long-term Stability**   | -              | -       | ±1%      | -       | RH/year      |
| **Signal Collecting Period** | -           | -       | 2        | -       | S            |

## Pin Layout

![](https://components101.com/sites/default/files/component_pin/DHT11%E2%80%93Temperature-Sensor-Pinout.jpg)

Source: [Components101](https://components101.com/sensors/dht11-temperature-sensor)

1. VCC - 3.3V or 5V
2. DATA - Serial Data Output
3. GND - Ground

## Operating Principle

The DHT11 Sensor uses two separate sensing components for monitoring

![](https://openlab.citytech.cuny.edu/cet4711/files/2018/05/DHT11-inside-1.jpg)

Source: [OPENLAB](https://openlab.citytech.cuny.edu/cet4711/dht11/)

--- 

### Humidity Sensing:

![](https://howtomechatronics.com/wp-content/uploads/2016/01/Humidity-Sensor-Working-Principle.jpg)

Source:  [howtomechatronics](https://howtomechatronics.com/tutorials/arduino/dht11-dht22-sensors-temperature-and-humidity-tutorial-using-arduino/)

To measure humidity the humidity sensing component has two electrodes with moisture holding substrate between them. So as the humidity changes, the conductivity of the substrate changes or the resistance between these electrodes changes. This change in resistance is measured and processed by IC which makes it ready to be read by MCU:s.

---

#### NTC Temperature Sensor Termistor:

![](https://howtomechatronics.com/wp-content/uploads/2016/01/Thermistor-Working-Principle.jpg)

Source: [howtomechatronics](https://howtomechatronics.com/tutorials/arduino/dht11-dht22-sensors-temperature-and-humidity-tutorial-using-arduino/)

For measuring temperature these sensors use a NTC temperature Sensor or a Thermistor. A Thermistor is a variable resistor that changes its resistance with change of temperature. These sensors are made by heating and compressing semiconductive materials like ceramics or polymers, which makes them respond with big resistance changes even from small temperature changes. The NTC means “Negative Temperature Coefficient”, which makes that the resistance decreases with increase of the temperature.

## Example Wiring

![](https://www.circuitbasics.com/wp-content/uploads/2015/10/Arduino-DHT11-Tutorial-3-Pin-DHT11-Wiring-Diagram.png)

Source: [circuit basics](https://www.circuitbasics.com/how-to-set-up-the-dht11-humidity-sensor-on-an-arduino/)

## Example Code

![](https://content.instructables.com/FRN/RZ50/J5IG2C57/FRNRZ50J5IG2C57.png?auto=webp&fit=bounds&frame=1)

## Considerations 

- Long-term exposure to strong sunlight and ultraviolet light may degrade the performance of the DHT11 sensor.
The quality of the connection wires affects communication quality and distance. It is recommended to use high-quality shielded wires.
- Storage: Store the sensor at a temperature between 10–40°C and humidity below 60% RH.
- Relative humidity is highly affected by temperature. Although the DHT11 uses temperature compensation technology to improve accuracy, it is still important to ensure that both the humidity and temperature sensors operate under the same temperature conditions. To avoid inaccurate readings, the DHT11 should be mounted away from heat sources or components that generate heat.

## Sources:

[Datasheet DHT11](https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf?srsltid=AfmBOooEU3JMqoZeAq8JgSuz7DrF6vj0RZB7ThfviPmG8Jo5OT00IRqX)

[howtomechatronics/DHT11](https://howtomechatronics.com/tutorials/arduino/dht11-dht22-sensors-temperature-and-humidity-tutorial-using-arduino/)

[Project Hub](https://projecthub.arduino.cc/arcaegecengiz/using-dht11-12f621)

[OPENLAB](https://openlab.citytech.cuny.edu/cet4711/dht11/)

[Circuit Basics](https://www.circuitbasics.com/how-to-set-up-the-dht11-humidity-sensor-on-an-arduino/)

[Components101](https://components101.com/sensors/dht11-temperature-sensor)


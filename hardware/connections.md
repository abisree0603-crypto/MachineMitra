# MachineMitra – Hardware Connections

## Hardware Interface Overview

The ESP32 WROOM-32 acts as the central controller and interfaces with the sensors, display and machine control components.

## Component Connections

| Component | Interface / Protocol | Connection Purpose |
|---|---|---|
| MPU6050 | I2C | Vibration-related acceleration data |
| DS18B20 | One-Wire | Machine casing temperature measurement |
| INA219 | I2C | Current and voltage monitoring |
| DHT11 | Digital GPIO | Ambient temperature and humidity |
| ILI9341 TFT Display | SPI | Displaying machine readings and status |
| XPT2046 Touch Controller | SPI | Touchscreen input |
| Relay Module | Digital GPIO | Motor control |
| Buzzer | Digital GPIO | Audible alerts |
| RGB LED | GPIO / PWM | Visual status indication |

## Communication Interfaces

### I2C
Used for communication with the MPU6050 and INA219 sensors.

### SPI
Used for communication with the ILI9341 TFT display and XPT2046 touch controller.

### One-Wire
Used by the DS18B20 temperature sensor.

### Digital GPIO
Used for the DHT11 sensor, relay, buzzer and RGB LED control.

## Note

The exact ESP32 GPIO pin assignments should be documented using the final tested circuit and firmware configuration. The interface descriptions above identify the communication methods and functions of each component.

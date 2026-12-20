# MachineMitra – Firmware

This folder contains the embedded firmware responsible for controlling and monitoring the MachineMitra hardware system.

## Controller

ESP32 WROOM-32 (38-pin)

## Development Environment

- Arduino IDE
- C/C++

## Firmware Responsibilities

- Reading sensor data from the connected hardware.
- Monitoring machine temperature, vibration, current and voltage.
- Processing sensor readings.
- Applying machine-specific operating thresholds.
- Implementing automated protection mechanisms.
- Controlling the relay-based motor operation.
- Activating buzzer and RGB LED alerts.
- Updating the TFT display.
- Communicating machine data to the web dashboard.

## Protection Logic

- Temperature hysteresis: 3°C.
- Vibration recovery threshold: 70% of the selected profile limit.
- Maximum restart attempts: 3 within a 3-minute window.
- Restart lockout when the restart limit is exceeded.

## Source Code

The main Arduino firmware will be maintained in this folder.

**Main firmware file:** `MachineMitra.ino`


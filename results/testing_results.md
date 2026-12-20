# MachineMitra – Testing Results

This document summarises the testing and evaluation aspects of the MachineMitra v4 Smart Machine Health & Production Tracker.

## 1. Hardware Monitoring

The hardware system integrates multiple sensors to monitor machine operating conditions.

| Parameter | Sensor / Component |
|---|---|
| Vibration | MPU6050 |
| Casing Temperature | DS18B20 |
| Current and Voltage | INA219 |
| Ambient Temperature and Humidity | DHT11 |

## 2. Machine Protection Testing

The system incorporates protection mechanisms based on machine-specific operating thresholds.

| Protection Feature | Configured Behaviour |
|---|---|
| Temperature Hysteresis | 3°C |
| Vibration Recovery | 70% of the selected profile limit |
| Restart Limit | Maximum 3 attempts |
| Restart Monitoring Window | 3 minutes |
| Restart Lockout | Activated when the restart limit is exceeded |

## 3. Machine Learning Evaluation

### CWRU Bearing Fault Detection

- Dataset: 1,682 vibration samples.
- Algorithm: Random Forest Classifier.
- Feature extraction: FFT.
- Validation: Leave-One-Load-Out Cross-Validation.
- Recorded accuracy: 99.6%.

### AI4I 2020 Process Failure Dataset

- Total records: 10,000.
- Training records: 7,000.
- Testing records: 3,000.
- Split: 70:30.

The AI4I testing dataset includes no-failure and four process failure categories.

## 4. Dashboard Functionality

The dashboard supports machine monitoring, online tripping control, maintenance record access and maintenance alerts.

View-only access restricts machine control and configuration changes while allowing users to view machine information.

## 5. Supporting Evidence

The following materials can be added to this folder as they become available:

- Hardware testing photographs.
- Dashboard screenshots.
- Machine monitoring results.
- Model evaluation outputs.
- Demonstration photographs and videos.


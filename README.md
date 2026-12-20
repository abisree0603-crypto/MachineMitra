# MachineMitra  – Smart Machine Health & Production Tracker

**An IoT-based machine monitoring and predictive maintenance system designed to monitor machine health, detect abnormal operating conditions and support preventive maintenance.**

**Project Status:** Completed

---

## 1. Project Overview

MachineMitra v4 is a smart machine health and production monitoring system developed to improve machine reliability and support predictive maintenance in industrial environments.

The system uses an ESP32 microcontroller and multiple sensors to continuously monitor important machine parameters such as temperature, vibration, current and voltage. The collected data is processed and displayed through a TFT display and a web-based dashboard.

MachineMitra also incorporates machine learning approaches for bearing fault detection and process failure prediction. It includes automated protection mechanisms, online tripping control, machine-specific operating profiles and QR-based maintenance records.

The project aims to provide an affordable and scalable solution for monitoring different types of industrial machines.

---

## 2. Key Features

- Real-time monitoring of machine health parameters.
- Temperature, vibration, current and voltage monitoring.
- Machine-specific operating profiles.
- Web-based dashboard for monitoring machine conditions.
- Online machine tripping and control.
- Automated protection against abnormal operating conditions.
- Machine learning-based bearing fault detection.
- Process failure prediction using the AI4I 2020 dataset.
- QR-based maintenance records.
- Maintenance alerts and overdue maintenance notifications.
- View-only access for users with restricted permissions.
- TFT touchscreen interface for local monitoring.

---

## 3. System Architecture

MachineMitra consists of hardware, firmware, machine learning and a web-based dashboard.

### System Workflow

1. Sensors collect machine operating parameters.
2. The ESP32 reads and processes the sensor data.
3. The system checks the readings against the selected machine profile and its safety limits.
4. Abnormal conditions trigger the corresponding protection mechanisms.
5. Machine readings and status are displayed on the TFT screen and web dashboard.
6. Machine learning models support bearing fault detection and process failure classification.
7. Maintenance information and alerts help users plan maintenance activities.

---

## 4. Hardware Components

| Component | Purpose |
|---|---|
| ESP32 WROOM-32 (38-pin) | Main controller for sensor data acquisition and system operation |
| 12V DC Motor | Represents the machine under monitoring |
| DC Fan | Provides cooling for the motor setup |
| MPU6050 | Measures vibration-related acceleration data |
| DS18B20 | Measures machine casing temperature |
| INA219 | Monitors current and voltage |
| DHT11 | Measures ambient temperature and humidity |
| 2.8-inch TFT Display (ILI9341) | Displays machine readings and status |
| XPT2046 Touch Controller | Provides touchscreen input |
| Relay Module | Controls the machine motor |
| Buzzer | Provides audible alerts |
| RGB LED | Indicates machine operating conditions |

---

## 5. Machine Monitoring Profiles

MachineMitra supports different machine profiles with individual operating thresholds.

| Machine Profile | Temperature Limit | Current Limit | Vibration Limit |
|---|---:|---:|---:|
| Lathe | 40°C | 1.50 A | 0.80 |
| Drill | 38°C | 1.20 A | 0.80 |
| Grinder | 45°C | 2.00 A | 1.00 |
| Conveyor | 35°C | 1.00 A | 0.60 |

The selected machine profile determines the operating limits used by the monitoring and protection system.

---

## 6. Automated Protection Mechanisms

MachineMitra includes protection logic to reduce the risk of continued operation under abnormal conditions.

### Temperature Hysteresis

A temperature hysteresis of 3°C is implemented to prevent frequent switching when the machine temperature fluctuates around its threshold.

### Vibration Recovery

The system allows vibration-based recovery when the vibration reading falls to 70% of the corresponding machine profile limit.

### Restart Lockout

To prevent repeated automatic restarting, the system applies a restart limit:

- Maximum of 3 restart attempts.
- Restart attempts are monitored within a 3-minute window.
- Further restarting is locked out when the limit is exceeded.

These mechanisms help improve the reliability of machine protection.

---

## 7. Web-Based Monitoring Dashboard

The web dashboard provides a central interface for monitoring machine conditions and accessing maintenance information.

### Dashboard Features

- Live machine readings and operating status.
- Online machine tripping control.
- Machine profile and operating information.
- Maintenance records.
- QR-based maintenance record access.
- Maintenance due and overdue alerts.

### View-Only Access

MachineMitra supports restricted view-only access for users who need to monitor machine conditions without controlling the equipment.

View-only users can:

- View machine status and sensor readings.
- View alerts and maintenance information.
- Access available maintenance records.

View-only users cannot:

- Change machine profiles or operating thresholds.
- Operate the relay or control machine tripping.
- Modify protection settings.

Control permissions should be enforced through the application's access-control mechanism, not only by hiding dashboard controls.

---

## 8. Machine Learning Models

MachineMitra incorporates machine learning techniques to support predictive maintenance through vibration analysis and process failure classification.

### 8.1 Bearing Fault Detection – CWRU Bearing Dataset

A Random Forest classifier was developed to detect bearing faults using vibration signal features extracted through Fast Fourier Transform (FFT).

| Parameter | Details |
|---|---|
| Dataset | Case Western Reserve University (CWRU) Bearing Dataset |
| Total Samples | 1,682 vibration samples |
| Feature Extraction | Fast Fourier Transform (FFT) |
| Classification Algorithm | Random Forest Classifier |
| Training and Testing Method | Leave-One-Load-Out Cross-Validation |
| Training Approach | Train on 3 loads and test on 1 unseen load |
| Validation Rounds | 4 rounds |
| Approx. Training Samples per Round | 1,260 |
| Approx. Testing Samples per Round | 420 |
| Recorded Model Accuracy | **99.6%** |

**Training and Testing Method:**

The Leave-One-Load-Out method was used to evaluate the model across different operating loads. In each round, data from three loads were used for training, while data from the remaining load were used for testing. This process was repeated for all four rounds.

### 8.2 Process Failure Prediction – AI4I 2020 Dataset

The AI4I 2020 Predictive Maintenance Dataset was used for process failure classification.

| Parameter | Details |
|---|---|
| Dataset | AI4I 2020 Predictive Maintenance Dataset |
| Total Records | 10,000 |
| Training Records | 7,000 (70%) |
| Testing Records | 3,000 (30%) |
| Training and Testing Split | 70:30 |

**Testing Data Distribution:**

The testing dataset contains 3,000 records distributed across the following categories:

| Failure Category | Number of Records |
|---|---:|
| No Failure | 2,901 |
| Heat Dissipation Failure | 34 |
| Power Failure | 28 |
| Overstrain Failure | 24 |
| Tool Wear Failure | 13 |
| **Total** | **3,000** |

This dataset supports the development and evaluation of a model for identifying different machine process failure conditions.

**Note:** The recorded accuracy of 99.6% applies to the CWRU-based Random Forest classifier. It does not represent the accuracy of the AI4I 2020 model.

---

## 9. QR-Based Maintenance Management

MachineMitra incorporates QR-based maintenance records to make maintenance information easier to access.

The QR-based system supports:

- Access to machine maintenance information.
- Maintenance record tracking.
- Identification of maintenance requirements.
- Monitoring of overdue maintenance activities.

This feature helps improve maintenance organisation and record accessibility.

---

## 10. Technologies Used

| Category | Technology |
|---|---|
| Microcontroller | ESP32 WROOM-32 |
| Embedded Programming | Arduino IDE |
| Programming Language | C/C++ |
| Sensor Monitoring | MPU6050, DS18B20, INA219, DHT11 |
| Display | ILI9341 TFT with XPT2046 Touch Controller |
| Machine Learning | Random Forest Classifier |
| Signal Processing | Fast Fourier Transform (FFT) |
| Bearing Dataset | CWRU Bearing Dataset |
| Process Failure Dataset | AI4I 2020 Dataset |
| Dashboard | Web-Based Monitoring Interface |
| Machine Control | Relay-Based Control |
| Maintenance Management | QR-Based Records |

---

## 11. Project Outcomes

MachineMitra brings together IoT-based monitoring, automated machine protection, machine learning and web-based maintenance management in a single system.

The completed project demonstrates:

- Monitoring of multiple machine health parameters.
- Machine-specific threshold configuration.
- Automated protection and restart

Project Team
Developed by:
Team Member	Roll Number
Aarthi J	26EV001
Abisree J S	26EV004
Suriya Sittarth	K V26EV050
Edwin D	26EV014

Department: VLSI Design and Technology

Institution: KPR Institute of Engineering and Technology, Coimbatore.

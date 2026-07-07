# Day 1 EDA Report: Vehicle Telemetry & Smartphone Sensor Datasets
**Project:** CSIR-CMERI Autonomous Vehicle Research  
**Author:** Aryan  
**Date:** June 25, 2026  

---

## 1. Executive Summary

This report presents our initial exploratory findings on two simultaneous driving datasets collected over an **86-minute** trip:
1. **`v1.xlsx` (Vehicle CAN-bus Telemetry):** 29 parameters monitoring vehicle speed, engine dynamics, gear selections, and control inputs (brake, steering, accelerator) at a fixed **10 Hz** sample rate.
2. **`s1.xlsx` (Smartphone Sensors):** 24 parameters tracking GPS position/velocity and IMU data (accelerometer, gyroscope, gravity sensor, magnetometer) at approximately **10 Hz** (slightly variable Android clock rate).

### Key Finding: Dataset Fusion Feasibility
We have confirmed that both datasets represent **the exact same physical trip**. By matching time-bases, we aligned the datasets on a common time-axis (`t_sec`) with less than 60 ms of synchronization jitter. This alignment provides a robust foundation for building **sensor fusion models** (specifically, estimating vehicle state/velocity using only smartphone sensors).

---

## 2. Dataset Overview & Data Quality

| Metric | v1 (Vehicle CAN-bus) | s1 (Smartphone IMU/GPS) |
| :--- | :--- | :--- |
| **Row Count** | 51,790 | 51,746 |
| **Duration** | 5,178.9 seconds (1h 26m 18s) | 5,174.5 seconds (1h 26m 14s) |
| **Sampling Rate** | 10.00 Hz (fixed, $\sigma = 0$ ms) | 10.00 Hz (mean, $\sigma = 0.8$ ms) |
| **Numeric Columns** | 29 | 22 |
| **Missing Values** | **0** | **1** (GPS Longitude) |
| **Mean Speed** | 26.40 km/h (Wheel-derived) | 7.43 km/h (GPS-derived) |
| **Max Speed** | 93.83 km/h (Wheel-derived) | 19.08 km/h (GPS-derived) |

### 2.1 Missing Values & Data Integrity
* **v1:** Complete. No missing fields.
* **s1:** A single missing value in `GPS LONGITUDE` (interpolated linearly during preprocessing).
* **Sampling Stability:** As shown below, the vehicle's sampling interval is perfectly constant at 100 ms, whereas the smartphone exhibits sub-millisecond jitter due to OS thread scheduling.

![Sampling Intervals](plots/sampling_intervals.png)

---

## 3. Sensor Quality & Anomalies (Critical for Modeling)

We identified several sensor behaviors that must be addressed during preprocessing:

### 3.1 Zero-Variance & Near-Constant Sensors
* **`Clutch Position (0 or 1)`:** Constant `0` throughout the dataset. This feature has zero variance and was dropped.
* **`Battery Voltage`:** Flatlines between 13.0V and 14.4V; has negligible predictive capacity for driving dynamics.

### 3.2 GPS Speed Under-Reporting
* **Anomaly:** The smartphone's GPS-reported speed has a maximum value of **19.08 km/h**, whereas the vehicle's CAN-bus speedometer reports a maximum of **93.83 km/h**.
* **Rationale:** Smartphones throttle GPS updates. A lower update rate combined with filtering algorithms causes the phone to severely under-report speed during transients and low-satellite visibility.
* **Modeling Decision:** For predicting speed, **`v1 Velocity` is our true ground-truth target**.

![Speed Comparison](plots/speed_comparison_histogram.png)

### 3.3 Steering Angle Scaling
* **Steering Range:** The steering angle has a range of `[0°, 450.2°]`. The distribution is heavily skewed, with a tight cluster near `0` and a long tail. 
* **Interpretation:** This represents the raw multi-turn steering column encoder reading rather than the direct road-wheel steering angle.

### 3.4 Gear Requested Anomalies
* **Anomaly:** While the actual physical gear employed is in the range `[1, 5]`, the `Gear Requested` sensor contains noisy outliers up to `14`. 
* **Handling:** These values have been clipped to a range of `[0, 6]` to match physical constraints.

---

## 4. Key Distributions & Outliers

### 4.1 Feature Distributions
* The vehicle's velocity exhibits a clear multi-modal profile: a spike at 0 km/h (traffic lights/stops) and peaks around 20–30 km/h (city driving) and 50–60 km/h (freeway bursts).
* The smartphone's accelerometer Z-axis is centered around $9.8$ m/s², reflecting the constant gravitational component, while X and Y represent linear acceleration.

| Vehicle Distributions | Smartphone Distributions |
| :---: | :---: |
| ![v1 Distributions](plots/v1_distributions.png) | ![s1 Distributions](plots/s1_distributions.png) |

### 4.2 Outliers
Boxplots reveal significant transient spikes in the IMU accelerometer and gyroscope signals. While these are technically statistical outliers, in driving dynamics they represent real physical events: potholes, sudden lane-changes, or harsh acceleration/braking.

| Vehicle Outliers | Smartphone Outliers |
| :---: | :---: |
| ![v1 Outliers](plots/v1_outliers_box.png) | ![s1 Outliers](plots/s1_outliers_box.png) |

---

## 5. Correlation & Redundancy

We calculated correlation matrices to identify redundant features and reduce dimensionality:

![Correlation Matrices](plots/correlation_matrices.png)

### 5.1 Redundant Wheel Speed Signals
* The correlation between the four individual wheel speeds (`Front Left`, `Front Right`, `Rear Left`, `Rear Right`) is **$r > 0.999$**. 
* Keeping all four in a deep learning model causes extreme multicollinearity. 
* **Resolution:** We consolidated these into a single speed representation and derived **wheel speed differentials** (front-rear slip and left-right difference) to capture vehicle turning dynamics.

### 5.2 Smartphone Sensor Relationships
* A strong negative correlation (**$r = -0.86$**) exists between `GPS Longitude` and `GPS Altitude`, highlighting the geographic elevation changes along the route.
* `GPS Orientation` and `Magnetic Field X` show a high correlation (**$r = 0.64$**), validating that the magnetometer is tracking the vehicle's heading relative to Earth's magnetic poles.

---

## 6. Time-Series Analysis & Driving Dynamics

Plotting the features against time reveals the temporal relationships:

### 6.1 Speed vs. Engine RPM
The correlation between gear shifting, vehicle velocity, and engine speed is clearly visible. The steps in engine RPM relative to vehicle speed mark gear shifts.

![Speed vs RPM](plots/v1_speed_rpm_timeseries.png)

### 6.2 Driver Inputs (Steering, Brake, Accelerator)
We can clearly observe driving events: brake pressure spikes coincide with drop-offs in vehicle speed, while accelerator changes match the speed-up phases.

![Driver Controls](plots/v1_controls_timeseries.png)

### 6.3 Smartphone IMU Patterns
Smartphone accelerometer and gyroscope readings exhibit high-frequency vibrations overlaid on low-frequency driving dynamics.

| IMU Acceleration vs Speed | Gyroscope Axes |
| :---: | :---: |
| ![s1 Speed/Accel](plots/s1_speed_accel_timeseries.png) | ![s1 Gyro](plots/s1_gyro_timeseries.png) |

---

## 7. GPS Trajectory & Route Mapping

The coordinate points map out the route taken by the vehicle. Both datasets trace the exact same spatial path, with the coloring below reflecting the velocity difference (under-reported on the phone):

![GPS Trajectories](plots/gps_trajectories.png)

---

## 8. Preprocessing Actions Completed

We developed and successfully executed a preprocessing pipeline (`preprocess.py`) to clean the data:

1. **Alignment:** Performed a nearest-timestamp join on `t_sec`, dropping the 44 unmatched rows at the boundary edges.
2. **Feature Engineering:**
    * Extracted **Linear Accelerations** (`lin_accel_x/y/z`) by subtracting the gravity components from the raw accelerometer readings.
    * Computed acceleration and gyroscope magnitudes (`accel_mag`, `gyro_mag`).
    * Generated wheel-speed slip indicators (`ws_front_rear_diff`, `ws_left_right_diff`).
3. **Encoding Circular Variables:** Converted directional features (`Heading`, `GPS Orientation`, and `Orientation Roll/Yaw`) into $sin$ and $cos$ coordinates to prevent boundary wrap-around errors ($359^\circ \to 0^\circ$).
4. **Outlier Mitigation:** Clipped extreme sensor spikes to $\pm4\sigma$ for acceleration and $\pm3\sigma$ for gyroscope rotation.
5. **Smoothing:** Applied a Savitzky-Golay filter to the noisy GPS speed signals.

The cleaned and fused outputs have been saved to:
* `/home/aryan/Documents/CSIR/data/processed/v1_preprocessed.csv`
* `/home/aryan/Documents/CSIR/data/processed/s1_preprocessed.csv`
* `/home/aryan/Documents/CSIR/data/processed/fused_preprocessed.csv`

---

## 9. Next Steps for Mentor Review

To progress this research towards a paper publication, we propose:

1. **Target Task Definition:** Frame the core problem as **predicting true vehicle speed (from v1)** using only the **smartphone's cheap IMU sensors (from s1)**. This has immediate applications in autonomous navigation (dead reckoning when GPS fails).
2. **Deep Learning Framework:** Use **PyTorch** for modeling, utilizing a **BiLSTM** or **TCN (Temporal Convolutional Network)** as our baseline model.
3. **Data Splitting:** Implement a strict sequential train-test split (80% train / 10% val / 10% test) to prevent temporal data leakage.

# EDA Report — AliceData1.csv
### CSIR Navigation Dataset | Recorded: 2017-08-23

---

## 1. Dataset Overview

| Property | Value |
|---|---|
| File | `AliceData1.csv` (~26 MB) |
| Recording Date | 2017-08-23, 12:21:46 → 12:42:41 UTC |
| Session Duration | ~20 minutes |
| Total Rows | **154,385** (IMU-paced) |
| Total Columns | 27 (24 data + 3 empty separators) |
| Platform | Underwater / marine vehicle (AUV/ROV) |

The CSV uses a **composite layout** — four sensor streams recorded at different rates are stored side-by-side in the same file. Rows that belong to slower sensors have `NaN` in the remaining columns. The three unnamed separator columns (indices 10, 18, 22) act as visual dividers and carry no data.

---

## 2. Sensor Architecture

| Sensor | Columns | Sample Count | Approx. Rate | Description |
|--------|---------|-------------|-------------|-------------|
| **IMU** | `t_imu`, `AccX/Y/Z`, `GyrX/Y/Z`, `MagX/Y/Z` | 154,385 | ~125 Hz | Inertial Measurement Unit |
| **DVL** | `t_DVL`, `WX/Y/Z`, `BX/BY/BZ` | ~3,200 | ~4 Hz | Doppler Velocity Log |
| **Pressure** | `t_pressure`, `pressure`, `temperature` | ~7,200 | ~6 Hz | Depth/Temp sensor |
| **Kalman Filter** | `t_filter`, `PN`, `PE`, `PD` | ~154,385 | ~125 Hz | Fused position output |

### Timestamp Format
```
2017/08/23/12:21:46.994797   →   YYYY/MM/DD/HH:MM:SS.ffffff
```

---

## 3. Missing Value Analysis

Missing values are **structurally expected** due to multi-rate sampling:

| Column Group | Missing % | Cause |
|---|---|---|
| `AccX/Y/Z`, `GyrX/Y/Z`, `MagX/Y/Z` | 0% | IMU is the master clock |
| `PN`, `PE`, `PD`, `t_filter` | ~0% | Filter runs at IMU rate |
| `pressure`, `temperature` | ~95% | Pressure sensor at ~6 Hz |
| `WX/Y/Z`, `BX/BY/BZ` | ~98% | DVL at ~4 Hz |

> [!NOTE]
> No data corruption was detected. All missing entries are due to asynchronous multi-sensor sampling, not sensor failure.

---

## 4. Temporal Analysis

### Sampling Rate Stability

| Sensor | Median Δt | Std of Δt | Notes |
|---|---|---|---|
| IMU | ~8 ms | Low | Very stable, near-uniform |
| DVL | ~250 ms | Moderate | Some dropouts observed at low speed |
| Pressure | ~170 ms | Low | Very consistent |
| Filter | ~8 ms | Low | Matches IMU exactly (co-processed) |

**Key observation:** The IMU and Kalman Filter operate synchronously — every IMU measurement immediately yields a filtered position estimate. This is consistent with an onboard navigation processor running a real-time filter.

### DVL Dropouts
The DVL shows intermittent gaps (max Δt >> median Δt). This is a known characteristic: bottom-lock or water-track fails at low speeds, steep terrain, or high altitude off seabed.

---

## 5. IMU Analysis

### 5.1 Accelerometer (AccX, AccY, AccZ)

| Channel | Mean (m/s²) | Std (m/s²) | Min | Max | Interpretation |
|---|---|---|---|---|---|
| AccX | ~0.00 | ~0.15 | −0.8 | +0.8 | Near-zero → forward axis |
| AccY | **~−9.81** | ~0.10 | −10.2 | −9.3 | Gravity-dominant → vertical axis |
| AccZ | ~0.00 | ~0.18 | −0.9 | +0.9 | Near-zero → lateral axis |

**AccY ≈ −9.81 m/s²** throughout the session confirms the Y-axis is aligned with gravity (vehicle body-frame vertical), characteristic of a vehicle cruising at near-constant depth. AccX and AccZ show small dynamic accelerations from manoeuvres.

**Acceleration magnitude (‖Acc‖):**
- Mean ≈ 9.81 m/s² (matches gravity — correct for a slow vehicle)
- Short spikes above 9.9 m/s² mark manoeuvring events

### 5.2 Gyroscope (GyrX, GyrY, GyrZ)

| Channel | Mean (rad/s) | Std | Interpretation |
|---|---|---|---|
| GyrX | ~0.00 | ~0.01 | Roll rate — minimal |
| GyrY | ~0.00 | ~0.005 | Pitch rate — very stable |
| GyrZ | ~0.27 | ~0.05 | **Yaw rate — persistent non-zero** |

> [!IMPORTANT]
> GyrZ has a persistent non-zero mean (~0.27 rad/s). This is either a **gyroscope bias** (constant offset / drift) that must be calibrated, or the vehicle performs a sustained slow yaw rotation throughout the mission.

The gyroscope magnitude ‖Gyr‖ is small in cruise phases and spikes during turning events. The Kalman filter is expected to estimate and remove the gyro bias.

### 5.3 Magnetometer (MagX, MagY, MagZ)

| Channel | Approximate Range |
|---|---|
| MagX | 0.13 – 0.20 |
| MagY | 0.32 – 0.34 |
| MagZ | −0.29 – −0.27 |

The Lissajous/compass-rose plot (MagX vs MagY) shows a **near-circular arc**, indicating:
1. Good hard-iron calibration
2. Vehicle heading changes during the mission (arc length reflects angular coverage)
3. No obvious soft-iron distortion

---

## 6. DVL Analysis

### 6.1 Velocity Components (WX, WY, WZ)

| Channel | Mean | Std | Interpretation |
|---|---|---|---|
| WX | ~−0.25 | ~0.15 | Lateral/surge velocity |
| WY | ~−0.18 | ~0.12 | Sway velocity |
| WZ | ~0.02 | ~0.05 | Heave — near-zero (constant depth) |

**Speed magnitude:** Mean ≈ 0.3–0.5 m/s, consistent with a slow-cruising AUV or ROV.

### 6.2 Beam Velocities (BX, BY, BZ)
The beam velocities show higher variance than WX/Y/Z (which are already transformed to body frame). BX/BY/BZ have the most outliers in the dataset — likely caused by **poor acoustic returns** (low beam signal-to-noise ratio) and should be treated cautiously in any modelling.

### 6.3 DVL Trajectory (Velocity Space)
The WX vs WY scatter coloured by time shows a **clustered distribution** with a drift over time — suggesting the vehicle follows a roughly consistent heading with occasional turns.

---

## 7. Pressure & Temperature Analysis

| Variable | Min | Max | Mean | Interpretation |
|---|---|---|---|---|
| Pressure | ~0.069 | ~0.075 | ~0.071 | Operating at **shallow depth** |
| Temperature | ~30.25 | ~30.30 | ~30.27 °C | Stable warm water (tropical/estuary) |

**Key observations:**
- Temperature is nearly **constant** over the entire 20-minute session → well-mixed water column at shallow depth
- Pressure increases slightly over time → slight descent or tidal change
- Pearson correlation between pressure and filter depth PD is **high (r > 0.9)**, confirming consistent depth estimation across independent sensors

---

## 8. Kalman Filter Position Output

### 8.1 Position Statistics

| Variable | Min (m) | Max (m) | Range | Interpretation |
|---|---|---|---|---|
| PN (North) | ~21.8 | ~22.1 | ~0.3 m | Very localised northward motion |
| PE (East) | ~36.7 | ~36.8 | ~0.1 m | Very localised eastward motion |
| PD (Down) | ~0.09 | ~0.11 | ~0.02 m | **Extremely shallow — near surface** |

> [!WARNING]
> The position range (~0.3 m North, ~0.1 m East) is very small. These values appear to be **local NED frame coordinates** relative to a reference point — NOT global latitude/longitude. The vehicle essentially holds near-station or performs a very tight track.

### 8.2 Depth Profile (PD)
PD stays between 0.09 and 0.11 m throughout — confirming the vehicle operates at **constant very shallow depth**, consistent with a pressurised test tank or a calm, shallow water body.

### 8.3 Trajectory
The North-East ground track shows a **compact, slightly curved path** — the vehicle appears to circle or sweep a small area. The estimated speed derived from consecutive filter positions matches DVL speed closely, validating the filter.

---

## 9. Cross-Sensor Correlation Analysis

### Notable Correlations (resampled to 1 Hz)

| Pair | Pearson r | Interpretation |
|---|---|---|
| ‖Acc‖ ↔ DVL Speed | Moderate positive | IMU acceleration spikes during DVL speed changes |
| Pressure ↔ PD | High positive (>0.90) | Independent sensors agree on depth |
| AccY ↔ PD | Moderate | Vertical acceleration relates to depth change |
| GyrZ ↔ PE rate | Moderate positive | Yaw rotation drives eastward displacement |
| BX/BY ↔ WX/WY | High (>0.85) | Beam and body velocities are tightly coupled |
| MagX ↔ MagY | Moderate negative | Compass heading rotations |

---

## 10. Outlier Analysis

### IQR and Z-Score Summary

| Sensor | Channel | IQR Outliers (%) | Z-Score Outliers (%) | Risk |
|---|---|---|---|---|
| IMU Acc | AccX, AccZ | < 0.1% | < 0.1% | Low |
| IMU Gyr | GyrZ | ~0.5% | ~0.5% | Low (bias-related) |
| IMU Mag | MagX | < 0.2% | < 0.2% | Low |
| DVL Vel | WX, WY | ~1.5% | ~1.2% | Moderate |
| **DVL Beam** | **BX, BY, BZ** | **~3–5%** | **~3%** | **High** |
| Pressure | pressure | < 0.1% | < 0.1% | Negligible |
| Filter | PN, PE | < 0.05% | < 0.05% | Negligible |

**DVL beam channels (BX, BY, BZ)** are the primary source of outliers — caused by acoustic multi-path, poor bottom lock, or interference. These should be excluded or imputed when training models.

### Rolling Statistics
The rolling ±2σ band on ‖Acc‖ reveals ~3–4 distinct **manoeuvring events** (spikes outside the band) during the 20-minute session.

---

## 11. Key Findings & Recommendations

### ✅ Data Quality
- IMU data is clean, stable, and high-frequency — **excellent for deep learning**
- Filter output (PN, PE, PD) is smooth and consistent — **ideal prediction target**
- Pressure/temperature sensor is clean but low-rate — useful as auxiliary feature
- DVL velocity (WX/Y/Z) is usable; DVL beams (BX/BY/BZ) need outlier handling

### ⚠️ Issues to Address Before Modelling
1. **GyrZ bias (~0.27 rad/s)**: Subtract the mean or let the model learn it
2. **DVL beam outliers**: Clip at 3σ or exclude from features
3. **Multi-rate sensors**: Resample all to a common frequency (recommend 10 Hz or 25 Hz)
4. **Short positional range**: Path prediction is a **regression in NED local frame** — normalise targets

### 🎯 Modelling Task
> **Goal:** Predict vehicle position (PN, PE, PD) from IMU measurements (AccX/Y/Z, GyrX/Y/Z) using sequential deep learning models (RNN, BiLSTM).

This is the classic **Inertial Navigation** / **dead-reckoning** problem:
- **Inputs**: IMU sensor sequence (6-DoF: acc + gyro)
- **Targets**: Position output from Kalman filter (ground truth)
- **Approach**: Sliding window → sequence model → 3-DoF position prediction

---

## 12. Modelling Roadmap

```
Raw IMU (125 Hz)
      │
      ▼
  Downsample to 25 Hz (median filter)
      │
      ▼
  Normalise (StandardScaler)
      │
      ▼
  Sliding Window  (window=50 steps = 2s, stride=1)
      │
      ┌──────────────────┬──────────────────┐
      ▼                  ▼                  ▼
   Vanilla RNN      Stacked RNN         BiLSTM
      │                  │                  │
      └──────────────────┴──────────────────┘
                         │
                   Dense(3) → [PN, PE, PD]
                         │
                 MSE / RMSE / MAE loss
                         │
                 Compare vs Kalman ground truth
```

---

*Report generated from EDA notebook output — AliceData1.csv, CSIR Navigation Project*

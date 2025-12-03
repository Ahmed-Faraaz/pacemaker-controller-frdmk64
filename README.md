# Pacemaker Controller – FRDM-K64 & DCM

This project implements a multi-mode cardiac pacemaker and an external Device Controller-Monitor (DCM).  
The system was developed for MT 3K04 based on the Boston Scientific Pacemaker System challenge.

The implementation runs on a **K64F Freedom board** (pacemaker) connected to an **STM32 Nucleo** board (heart simulator) with driver circuitry. Pacemaker control logic is modeled and auto-generated from **MATLAB Simulink/Stateflow**, and the DCM is built in **Python** with a GUI and SQL-backed parameter storage. :contentReference[oaicite:1]{index=1}

---

## Features

### Supported Pacemaker Modes

The pacemaker supports the following permanent pacing modes: :contentReference[oaicite:2]{index=2}

- **AOO** – Atrial asynchronous pacing  
- **VOO** – Ventricular asynchronous pacing  
- **AAI** – Atrial demand pacing  
- **VVI** – Ventricular demand pacing  
- **AOOR / VOOR** – Rate-adaptive versions of AOO / VOO  
- **AAIR / VVIR** – Rate-adaptive versions of AAI / VVI  
- **DDDR** – Dual-chamber, rate-responsive pacing

Each mode supports programmable parameters such as:

- **Pulse characteristics:** amplitude, pulse width  
- **Rate characteristics:** lower/upper rate limits, refractory periods, AV delay  
- **Rate-adaptive parameters:** reaction/recovery time, response factor, activity threshold, max sensor rate :contentReference[oaicite:3]{index=3}  

---

## Pacemaker Design Overview

### Hardware Platform

- **K64F Freedom board** representing the pacemaker  
- **STM32 Nucleo board** representing the heart  
- Custom **driver circuits** for pacing and sensing atrial/ventricular activity :contentReference[oaicite:4]{index=4}  

### Architecture

The Simulink model is divided into three main sections: :contentReference[oaicite:5]{index=5}  

1. **DCM Interface**
   - Handles hardware inputs, accelerometer data, and serial communication.
2. **Main Stateflow**
   - Core decision-making logic for all pacing modes.
   - Implements mode selection, rate adaptation, sensing, and pacing sequences.
3. **Hardware Outputs**
   - Maps abstract pin states to physical output pins for pacing, sensing, LEDs, and impedance control.

Hardware inputs include digital comparators (atrial/ventricular sense) and analog ECG signals.  
Hardware outputs drive capacitors and switches that implement the actual pacing pulses to the heart model. :contentReference[oaicite:6]{index=6}  

### Rate-Adaptive Subsystem

A dedicated subsystem processes **accelerometer data** to estimate activity level and generate a **target pacing rate** between the Lower Rate Limit (LRL) and Max Sensor Rate (MSR). :contentReference[oaicite:7]{index=7}  

Key steps:

- Compute accelerometer magnitude and smooth it via a moving standard deviation.
- Map activity level to a target rate using response factor and programmable thresholds.
- Gradually adjust the sensor-controlled rate toward the target using reaction and recovery times.

This produces a natural increase/decrease in pacing rate with patient activity.

---

## Mode Implementations (High-Level)

Each mode is implemented as a Stateflow state with **Charging** and **Pacing** child states: :contentReference[oaicite:8]{index=8}  

- **AOO / VOO:**  
  - Asynchronous pacing at a fixed rate derived from `LRL`.  
  - Cycles between charging capacitors and delivering a pacing pulse to the atrium or ventricle.

- **AAI / VVI:**  
  - Demand pacing with sensing and inhibition.  
  - Uses refractory periods (ARP/VRP) and comparator inputs to avoid double sensing. :contentReference[oaicite:9]{index=9}  

- **AOOR / VOOR, AAIR / VVIR:**  
  - Extend AOO/VOO and AAI/VVI with **rate-adaptive periods** derived from the rate-adaptive subsystem. :contentReference[oaicite:10]{index=10}  

- **DDDR:**  
  - Dual-chamber pacing with sensing in both atrium and ventricle.  
  - Incorporates AV delay, rate adaptation, and coordinated pacing between chambers. :contentReference[oaicite:11]{index=11}  

---

## Device Controller-Monitor (DCM)

The DCM is a Python application providing: :contentReference[oaicite:12]{index=12}  

- **GUI** with Tkinter
- **User authentication** (up to 10 users) and secure passwords
- **Per-user programmable parameters** for all supported modes
- **Electrocardiogram (Egram) window** to display incoming signals
- **SQL database** for storing users and parameters
- **Serial communication module** for bi-directional telemetry using UART:
  - Byte packing/unpacking of parameter arrays
  - Assurance checks and send/receive confirmation

---

## Requirements Summary

Key pacemaker requirements (sample): :contentReference[oaicite:13]{index=13}  

- Implement all specified modes (AOO, VOO, AAI, VVI, AOOR, VOOR, AAIR, VVIR, DDDR).  
- Support programmable pulse and rate parameters.  
- Provide **hardware hiding** through Simulink subsystems.  
- Implement **rate-adaptive functionality** based on physical activity.  
- Communicate with the DCM via a serial link.

Key DCM requirements (sample): :contentReference[oaicite:14]{index=14}  

- Display and edit all programmable parameters per user.  
- Store up to 10 users with credentials.  
- Indicate communication status and pacemaker identity.  
- Graph electrocardiogram data and support future ECG features.  
- Reliably program/interrogate the pacemaker using UART.

---

## Testing

The report includes extensive test cases for:   

- Each pacemaker mode (AOO/VOO, AAI/VVI, AOOR/VOOR, AAIR/VVIR, DDDR)  
- DCM authentication, parameter validation, and edge cases  
- Serial communication scenarios (no device, known device, new device)  
- Electrocardiogram window behavior and UI responsiveness



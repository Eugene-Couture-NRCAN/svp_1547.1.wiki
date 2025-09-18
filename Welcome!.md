# IEEE 1547 Test Script Library (`p1547.py`)

## Overview

This Python module implements a comprehensive framework for testing **Distributed Energy Resources (DERs)** in compliance with the **IEEE 1547.1-2020** standard. It provides classes and utilities for configuring test parameters, executing test sequences, logging data, and validating criteria across various DER functionalities such as **Volt-Var**, **Volt-Watt**, **Frequency-Watt**, **Constant Power Factor**, and more.

here a diagram that show the whole Class structure:

![old_p1547_description-P1547 drawio](https://github.com/user-attachments/assets/8f321004-4a9c-475f-b8cb-5de4b7f402ff)

---

## 📦 Module Metadata

- **Version**: `1.4.3`
- **Authors**: Sandia National Labs, SunSpec Alliance, CanmetENERGY (Natural Resources Canada)
- **License**: BSD-style license with redistribution conditions

---

## 📚 Class & Function Documentation
---

### `EutParameters`
Represents the **Equipment Under Test (EUT)** parameters.

* **Attributes**:
- `v_nom`, `s_rated`, `v_high`, `v_low`: Voltage and power ratings
- `f_nom`, `f_max`, `f_min`: Frequency limits
- `phases`: Number of phases
- `p_rated`, `p_min`, `var_rated`: Power ratings
- `absorb`: Absorption capability
- `MRA`: Minimum Required Accuracy for measurements

---

### `UtilParameters`
Utility class for managing test script metadata.

* **Attributes**:
- `step_label`, `pwr`, `curve`, `filename`
- `script_complete_name`: Full name of the script

* **Methods**:
- `reset_curve`, `reset_pwr`, `reset_filename`
- `set_step_label`, `get_step_label`
- `get_script_name`, `get_params`

---

### `DataLogging`
Handles data acquisition and logging during tests.

* **Key Features**:
- Measurement mapping (`type_meas`)
- Time response logging (`tr_value`)
- Result summary generation
- Measurement total/average across phases

---

### `CriteriaValidation`
Validates test criteria based on IEEE 1547 specifications.

* **Features**:
- Target value definition
- Min/max value calculation
- Transient and steady-state evaluation
- Open loop response modeling

---

### `ImbalanceComponent`
Manages voltage imbalance test configurations.

* **Features**:
- Fixed or calculated magnitude/angle settings
- Grid simulator configuration
- Supports RMS, individual phase, and positive sequence voltage responses

---

### `HilModel`
Represents a **Hardware-in-the-Loop (HIL)** simulation model.

* **Features**:
- Nominal voltage/frequency setup
- Input scaling and offset configuration
- MATLAB variable injection
- Time path signal configuration

---

## ⚡ DER Functional Test Classes

Each class below inherits from `EutParameters` and `UtilParameters`.

---

### `VoltVar`
Implements **Volt-Var** functionality.

* **Features**:
- Curve setup from IEEE 1547 Tables 25–27
- Voltage step dictionary generation
- Reactive power response validation

---

### `VoltWatt`
Implements **Volt-Watt** functionality.

* **Features**:
- Curve setup from Tables 31–33
- Voltage step generation
- Power clamping and rounding

---

### `ConstantPowerFactor`
Implements **Constant Power Factor** test.

* **Features**:
- Power factor-based reactive power calculation
- Curve interpolation

---

### `ConstantReactivePower`
Implements **Constant Reactive Power** test.

* **Features**:
- Fixed reactive power response
- Voltage-based step generation

---

### `FrequencyWatt`
Implements **Frequency-Watt** functionality.

* **Features**:
- Curve setup from Tables 34–37
- Frequency step generation for above/below nominal
- Power response modeling

---

### `Interoperability`
Implements **Interoperability** tests.

* **Features**:
- Settings and monitoring test configuration
- Result summary generation

---

### `WattVar`
Implements **Watt-Var** functionality.

* **Features**:
- Curve setup from Tables 28–30
- Power step generation
- Reactive power response modeling

---

### `LimitActivePower`
Implements **Limit Active Power** functionality.

* **Features**:
- Voltage and frequency-based reactive power limitation

---

### `Unintentional Islanding`
Implements **Unintentional Islanding** test.

* **Features**:
- Active power response to voltage changes
- Islanding detection and validation

---

### `Prioritization`
Implements **Prioritization** of DER functions.

* **Features**:
- Combines multiple functions (VV, CPF, CRP, WV)
- Step generation with voltage, frequency, and power combinations

---

## 🧪 Ride-Through Test Classes

These classes extend `HilModel`, `EutParameters`, and `DataLogging`.

---

### `VoltageRideThrough`
Implements **Voltage Ride-Through (VRT)** tests.

* **Features**:
- LVRT and HVRT sequences
- Test condition setup
- Waveform header configuration

---

### `FrequencyRideThrough`
Implements **Frequency Ride-Through (FRT)** tests.

* **Features**:
- LFRT and HFRT sequences
- ROCOF (Rate of Change of Frequency) modeling
- Waveform and RMS header generation

---

### `PhaseChangeRideThrough`
Implements **Phase Change Ride-Through (PCRT)** tests.

* **Features**:
- Phase angle manipulation
- Sequence generation
- Data logging configuration

---

## 🧾 Compliance Tables

The script references multiple IEEE 1547 tables for default settings:
- **Volt-Var**: Tables 25–27
- **Volt-Watt**: Tables 31–33
- **Watt-Var**: Tables 28–30
- **Frequency-Watt**: Tables 34–37
- **Ride-Through**: Tables for LVRT, HVRT, LFRT, HFRT, PCRT

---

## 🧠 Summary

This script is a robust and modular implementation of IEEE 1547.1-2020 testing procedures for DERs. It supports:
- Parameter configuration
- Curve-based response modeling
- Real-time data acquisition
- Criteria validation
- HIL integration

## Example of the Script workflow:

Here is a diagram that shows the workflow of using this library for the Prioritization function:

![old_p1547_description-PRI example drawio](https://github.com/user-attachments/assets/0a29d447-cf92-46b1-9734-01122d7eb139)

 

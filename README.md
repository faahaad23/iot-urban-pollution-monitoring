# IoT-Based Urban Road Pollution Monitoring

An undergraduate research project exploring low-cost, IoT-assisted monitoring of environmental conditions on urban roads in Dhaka, Bangladesh.

The prototype collects three sensor readings:

- **Noise:** KY-037 sound sensor (raw analog readings; calibration is required before reporting dB).
- **Air quality:** ENS160 eCO₂ estimate (ppm). This is an equivalent CO₂ estimate, not a direct measurement of CO₂ emissions.
- **Temperature:** AHT21/AHTX0-compatible temperature sensor (°C).

The repository contains Arduino firmware, serial data-collection code, CSV datasets, and initial machine-learning experiments.

> **Research note:** Sensor readings and model outputs should be treated as prototype measurements/experimental results. Do not describe raw KY-037 values as calibrated dB or ENS160 eCO₂ as direct CO₂ emissions without a documented calibration and validation procedure. Confirm which CSV records are field measurements and which are generated/test data before using them in publications.

## Project overview

The system is designed around a sensor node connected to a microcontroller. The firmware reads the sensors and transmits comma-separated values over USB serial. A Python collector can timestamp and save the incoming stream as CSV. The resulting dataset can then be inspected and used for exploratory analysis and predictive modelling.

### Research objectives

1. Explore a low-cost approach to collecting environmental readings on urban roads.
2. Record noise-related readings, eCO₂ estimates, and ambient temperature.
3. Organize time-stamped measurements for exploratory analysis.
4. Investigate relationships between environmental variables using appropriate statistical and machine-learning methods.
5. Support evidence-informed discussion of urban environmental monitoring.

## Hardware

| Component | Role | Output |
|---|---|---|
| KY-037 | Sound-level sensing module | Analog value (requires calibration for dB) |
| ENS160 | Air-quality sensor | eCO₂ estimate (ppm) |
| AHT21 / compatible AHTX0 | Temperature sensing | Temperature (°C) |
| Arduino-compatible board | Sensor interface and serial output | USB serial stream |

The exact board, wiring, sensor breakout versions, and calibration procedure should be documented for reproducibility.

## Repository structure

```text
iot-urban-pollution-monitoring/
├── README.md
├── requirements.txt
├── .gitignore
├── air_pol.py                 # Earlier classification experiment
├── app.py                     # Earlier model-training experiment
├── fahad.py                   # Original serial CSV collector
├── fahad.csv                  # Small sample capture
├── fahhhhhhhhhhad.ino         # Arduino sensor firmware
├── iot_pol_data.csv           # Dataset used in the classification experiment
├── iot_pollution_12hr.csv.csv  # Time-series dataset
├── docs/
│   └── PROJECT_DOCUMENTATION.md
└── src/
    ├── collect_serial_data.py
    └── analyze_data.py
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/faahaad23/iot-urban-pollution-monitoring.git
cd iot-urban-pollution-monitoring
```

### 2. Create a virtual environment

Windows:

```bash
py -m venv .venv
.venv\\Scripts\\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Upload the firmware

Open `fahhhhhhhhhhad.ino` in the Arduino IDE, install the required libraries listed below, select the correct board and port, and upload.

Arduino libraries used by the current firmware:

- Wire (Arduino core)
- Adafruit AHTX0
- DFRobot ENS160

Check the I²C addresses and wiring against the exact sensor breakout boards. The firmware currently initializes the ENS160 at address `0x53`.

### 5. Collect serial data

Close the Arduino IDE Serial Monitor before running the Python collector because a serial port can normally be opened by only one program at a time.

```bash
python src/collect_serial_data.py --port COM5 --baud 9600 --output data/live_capture.csv
```

Replace `COM5` with the correct port on your computer. On macOS/Linux, the port may look like `/dev/ttyUSB0` or `/dev/ttyACM0`.

Press `Ctrl+C` to stop collection safely.

### 6. Inspect a CSV dataset

```bash
python src/analyze_data.py --input iot_pollution_12hr.csv.csv --output-dir outputs
```

The analysis script validates the available columns, prints descriptive statistics, and creates time-series plots when the required variables are present.

## Data format

The serial collector writes the following columns:

| Column | Meaning | Unit |
|---|---|---|
| `Timestamp` | Time the computer received the serial reading | Local computer time |
| `Noise` | KY-037 analog reading | Raw ADC units, unless calibrated |
| `eCO2` | ENS160 equivalent CO₂ estimate | ppm |
| `Temperature` | AHT sensor temperature | °C |

Existing CSV files use more than one naming convention. Check the header row before selecting a file for analysis. The original datasets are retained for traceability; they are not silently rewritten by the analysis scripts.

## Machine-learning notes

The repository includes early experiments using scikit-learn. Before reporting model performance:

- Identify whether the target variable is continuous (regression) or categorical (classification).
- Document the meaning and origin of every target/label column.
- Use chronological train/test splits for time-series forecasting rather than randomly mixing future and past observations.
- Fit preprocessing only on training data.
- Report appropriate metrics and a baseline.
- Avoid claiming that correlation or prediction establishes causation.
- Do not use synthetic or simulated records as field observations.

The existing `air_pol.py` is an earlier classification experiment and may require dataset/path adjustments. The scripts in `src/` provide a cleaner starting point for data collection and exploratory analysis.

## Limitations

- KY-037 is a basic sound sensor module. Its analog output is not a calibrated sound-pressure measurement in dB.
- ENS160 reports eCO₂, an estimate derived from sensor response, not a direct measurement of atmospheric CO₂ emissions.
- Temperature alone does not establish an urban heat-island effect. That requires a suitable spatial/temporal comparison and a defined reference area.
- Sensor placement, weather, traffic conditions, warm-up time, calibration, and data quality affect measurements.
- Model results depend on dataset quality, sample size, and the validity of the target labels.

## Reproducibility and research integrity

For a thesis or paper, include the actual sensor model and board, circuit/wiring diagram, firmware version, sampling interval, sensor warm-up and calibration procedure, collection location and date/time, data-cleaning steps, train/test strategy, and software versions. Keep a clear distinction between measured, processed, and simulated data.

## Author

**Sharif Abdulla Al Fahad**  
Computer Science and Engineering  
Primeasia University, Bangladesh

## Acknowledgement

This repository is maintained as an academic project. Please contact the author before reusing unpublished research material or datasets.

## Citation

If you use this repository, cite the project repository and the corresponding thesis once its final title, author details, and publication information are confirmed.

# Fusion Sensor Monitoring and Alert System

A Python-based real-time monitoring project that simulates fusion reactor sensors, detects unsafe conditions, generates alerts, and logs critical events using a modular architecture.

---

## Features

- Real-time sensor monitoring
- Temperature, magnetic field, and pressure simulation
- Automatic alert generation
- Event logging system
- Modular Python architecture
- Continuous monitoring loop

---

## Project Structure

```bash
Fusion-Sensor-System/
│
├── main.py          # Main execution file
├── sensors.py       # Sensor simulation module
├── alerts.py        # Alert handling logic
├── logs.txt         # Alert and event logs
└── README.md        # Project documentation
```

---

## Technologies Used

- Python
- Random Module
- File Handling
- Time Module

---

## Sensor Parameters

| Parameter | Range |
|---|---|
| Temperature | 200°C – 1200°C |
| Magnetic Field | 1.0T – 15.0T |
| Pressure | 0.5Pa – 5.0Pa |

---

## Alert Conditions

| Condition | Threshold |
|---|---|
| High Temperature | > 1000°C |
| Magnetic Instability | > 12 Tesla |
| High Pressure | > 4 Pa |

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/fusion-sensor-monitoring.git
```

Move into the project directory:

```bash
cd fusion-sensor-monitoring
```

Run the project:

```bash
python main.py
```

---

## Example Output

```text
Temp=1127C | Magnetic=13.17T | Pressure=4.02Pa

ALERT: HIGH TEMPERATURE
ALERT: MAGNETIC FIELD UNSTABLE
ALERT: PRESSURE TOO HIGH
```

---

## How It Works

1. Sensor values are generated randomly
2. Values are checked against safety thresholds
3. Alerts are generated for unsafe conditions
4. Critical events are stored in `logs.txt`
5. Monitoring repeats every 2 seconds

---

## Future Enhancements

- IoT sensor integration
- Web dashboard
- Database support
- AI-based predictive monitoring
- Cloud integration
- Email/SMS alerts
- Data visualization

---

## Applications

- Fusion reactor simulations
- Industrial monitoring systems
- IoT safety systems
- Educational projects
- Scientific laboratories

---

## License

This project is open-source and available for educational and development purposes.

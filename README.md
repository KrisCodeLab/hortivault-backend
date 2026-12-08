# HortiVault 🌱

HortiVault is a greenhouse monitoring project built with an ESP32, Python, PostgreSQL, and a web dashboard. It collects environmental readings, evaluates configured thresholds, and displays current measurements. The project is also a hands-on way to learn how firmware, a backend, and a browser application work together.

## Architecture

```text
ESP32 / MicroPython
        │ USB serial · MEASUREMENT| JSON packets
        ▼
Python backend ─────► PostgreSQL
        │ FastAPI
        ▼
Web dashboard
```

The ESP32 reads air temperature, relative humidity, soil temperature, soil moisture, and light intensity. The backend validates incoming packets, calculates vapor pressure deficit (VPD) and estimates photosynthetic photon flux density (PPFD), stores measurements in PostgreSQL, and evaluates threshold events. FastAPI serves the latest in-memory snapshot to the dashboard.

## Hardware

The firmware runs on an ESP32 with MicroPython. All sensors are from DFRobot.

| DFRobot SKU | Sensor | Measures | Firmware status |
| --- | --- | --- | --- |
| `SEN0546` | I²C Temperature & Humidity Sensor (stainless steel shell) | Air temperature and relative humidity | Integrated |
| `KIT0021` | Gravity Waterproof DS18B20 Temperature Sensor Kit | Soil temperature | Integrated |
| `SEN0308` | Gravity IP65 Capacitive Soil Moisture Sensor | Relative soil moisture | Integrated |
| `SEN0562` | Gravity I²C IP68 Waterproof Ambient Light Sensor | Illuminance in lux | Integrated |
| `SEN0368` | Non-contact IP65 Capacitive Liquid Level Sensor | Liquid level detection | Not yet implemented |

Sensor IDs, calibration values, and test modes are configured in the firmware's `sensor_settings.json`. Pin assignments are defined in the firmware's `config.py`.

## Repositories

| Repository | Role |
| --- | --- |
| [Backend](https://github.com/KrisCodeLab/hortivault-backend) | Serial ingestion, packet validation, calculations, PostgreSQL storage, and the HTTP API |
| [Firmware](https://github.com/KrisCodeLab/hortivault-firmware) | ESP32 sensor drivers, sensor configuration, and serial output |
| [Frontend](https://github.com/KrisCodeLab/hortivault-frontend) | Live dashboard built with HTML, CSS, JavaScript, and Vite |

## Local setup

You need Python 3, a PostgreSQL database, and an ESP32 running the HortiVault firmware to receive live measurements.

From the backend repository, create and activate a virtual environment, then install the dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi uvicorn pyserial psycopg2-binary jsonschema
```

Create a local configuration from the template:

```bash
cp -n config_template.py config.py
```

Set the serial device and baud rate, database connection details, API host and port, and any sensor thresholds in `config.py`. For the default frontend proxy, bind the API to `127.0.0.1:8000`. Keep `config.py` local because it contains database credentials. Git ignores it.

The backend expects an existing PostgreSQL schema with `sensors`, `sensor_data`, and `events` tables. This repository does not yet include schema migrations. To persist measurements for a sensor, its `sensors.technical_id` must match the ID sent by the firmware.

Start the backend from this repository:

```bash
python main.py
```

## API

| Endpoint | Response |
| --- | --- |
| `GET /api/health` | Confirms that the API is responding |
| `GET /api/live` | Returns the latest measurement snapshot, keyed by technical sensor ID |

The live snapshot is empty until a measurement packet has been processed.

## Roadmap

- Improve serial diagnostics and reconnect handling.
- Strengthen PostgreSQL transaction handling and event consistency.
- Extend the dashboard with historical measurements and sensor settings.
- Explore MQTT, container deployment, and greenhouse automation.

## License

[MIT](LICENSE)

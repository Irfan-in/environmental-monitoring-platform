# Integrated Environmental Monitoring Platform (IEMP)

Real-time indoor and outdoor environmental monitoring system built with an **ESP32 + DHT22** sensor node, a **FastAPI + SQLite** backend (with **Open-Meteo** weather integration), and a cross-platform **Flutter** dashboard featuring a native **Android home screen widget**.

---

## Architecture

```
┌────────────────────────────┐         HTTP POST          ┌───────────────────────────────────┐
│  ESP32 Sensor Node         │ ─────────────────────────► │  FastAPI Backend                  │
│  • DHT22 (Temp / Humidity) │     /api/indoor/reading    │  • SQLite persistence             │
│  • SSD1306 OLED (128x64)   │                            │  • Open-Meteo outdoor sync (15m)  │
└────────────────────────────┘                            │  • Heat index & comfort metrics   │
                                                          │  • Threshold alerts & web UI      │
                                                          └─────────────────┬─────────────────┘
                                                                            │ REST API (JSON)
                                                                            ▼
                                                          ┌───────────────────────────────────┐
                                                          │  Flutter Client (Android / Web)   │
                                                          │  • Live 30-min rolling trend      │
                                                          │  • Indoor vs. outdoor comparison  │
                                                          │  • 24-hour historical charts      │
                                                          │  • Advisories & threshold config  │
                                                          │  • Native Android home widget     │
                                                          └───────────────────────────────────┘
```

---

## Repository Structure

```
.
├── render.yaml                                 # Render deployment blueprint
└── environmental_monitoring_platform/
    ├── backend/
    │   ├── app/
    │   │   ├── main.py                         # FastAPI app & background weather sync
    │   │   ├── config.py                       # Environment-based configuration
    │   │   ├── database.py                     # SQLite schema & initialization
    │   │   ├── crud.py                         # Database queries
    │   │   ├── schemas.py                      # Pydantic request/response models
    │   │   ├── routers/                        # API route modules (indoor, outdoor, comparison, history, alerts, auth, sync)
    │   │   └── services/                       # Alert evaluation, heat index/comfort, Open-Meteo client
    │   ├── static/                             # Built-in lightweight web dashboard
    │   ├── tests/test_api.py                   # Backend unit/integration tests
    │   ├── requirements.txt
    │   └── run_server.py                       # Universal server entrypoint (FastAPI or stdlib fallback)
    ├── esp32/
    │   ├── esp32_sensor_node/
    │   │   └── esp32_sensor_node.ino           # Arduino firmware (DHT22 + SSD1306 OLED)
    │   ├── platformio.ini                      # PlatformIO build configuration
    │   ├── simulator.py                        # CLI ESP32 telemetry simulator
    │   ├── circuit_diagram.md                  # Wiring & pinout guide
    │   ├── diagram.json                        # Wokwi circuit schematic (ESP32 + DHT22 + SSD1306)
    │   └── wokwi.toml                          # Wokwi simulator config
    └── frontend/
        ├── lib/
        │   ├── main.dart                       # App entry point & theming
        │   ├── models/                         # Telemetry, comparison, chart & alert models
        │   ├── providers/environment_provider.dart
        │   ├── screens/                        # Dashboard, Compare, Charts, Alerts
        │   ├── services/                       # API, local cache & Android widget sync
        │   ├── theme/wx_style.dart             # Material theme & trend chart widgets
        │   └── widgets/comparison_bar.dart
        ├── android/                            # Android project & native home screen widget
        ├── test/widget_test.dart
        └── pubspec.yaml
```

---

## Key Features

- **Live Indoor Telemetry**: ESP32 reads temperature and humidity from a DHT22 sensor, renders values on a local 0.96" I2C OLED display, and posts readings every 5 seconds.
- **Outdoor Weather Integration**: Fetches live conditions (temperature, humidity, wind speed, WMO weather code, day/night state) from the Open-Meteo API with SQLite caching.
- **Dashboard & 30-Minute Trend**: Displays current indoor/outdoor metrics, apparent ("feels like") temperature, live connection status, and a rolling 30-minute indoor trend graph.
- **Indoor vs. Outdoor Comparison**: Calculates temperature/humidity differentials, heat index, and ventilation recommendations.
- **24-Hour Historical Charts**: Dual-line temperature and humidity curves across dates using `fl_chart`.
- **Alerts & Advisories**: Logs threshold violations with configurable min/max limits for temperature and humidity.
- **Android Home Screen Widget**: Native `AppWidgetProvider` displaying live readings directly on the launcher.
- **Web Preview Dashboard**: Lightweight HTML/CSS/JS dashboard served at `/` from the backend.

---

## Getting Started

### 1. Backend

```bash
cd environmental_monitoring_platform/backend
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python run_server.py
```

- API Base URL: `http://localhost:8080`
- Swagger Docs: `http://localhost:8080/docs`
- Web Dashboard: `http://localhost:8080/`

#### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `HOST` | `0.0.0.0` | Server bind host |
| `PORT` | `8080` | Server port |
| `WEATHER_CITY` | `Periya, Kerala` | Default location label |
| `WEATHER_LAT` | `12.3980` | Latitude for Open-Meteo |
| `WEATHER_LON` | `75.0945` | Longitude for Open-Meteo |
| `WEATHER_SYNC_INTERVAL` | `900` | Weather sync interval (seconds) |

Run backend tests:

```bash
python -m unittest discover -s tests -v
```

### 2. ESP32 Firmware (or Simulator)

- **Physical hardware**: Open `environmental_monitoring_platform/esp32/esp32_sensor_node/esp32_sensor_node.ino` in the Arduino IDE (or build with PlatformIO using `platformio.ini`). Update `WIFI_NETWORKS` and `SERVER_URL` for your environment. See [`circuit_diagram.md`](environmental_monitoring_platform/esp32/circuit_diagram.md) for wiring (`DHT22 → GPIO 4`, `SSD1306 SDA → GPIO 21`, `SCL → GPIO 22`).
- **No hardware? Use the simulator**:
  ```bash
  cd environmental_monitoring_platform/esp32
  python simulator.py --mode normal
  ```
- **Wokwi**: Load `environmental_monitoring_platform/esp32/diagram.json` and `wokwi.toml`.

> **Security note:** Replace placeholder/personal Wi-Fi credentials in `esp32_sensor_node.ino` before flashing or pushing to a public repository.

### 3. Flutter Frontend

```bash
cd environmental_monitoring_platform/frontend
flutter pub get
flutter run
```

See [`environmental_monitoring_platform/frontend/README.md`](environmental_monitoring_platform/frontend/README.md) for platform-specific instructions. By default, `ApiService.defaultBaseUrl` points to the Render deployment; update it or configure a custom server URL in the app for local development.

---

## Core API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/indoor/reading` | Ingest ESP32 reading |
| `GET` | `/api/indoor/latest` | Latest indoor reading & online status |
| `GET` | `/api/outdoor/latest` | Latest outdoor weather reading |
| `POST` | `/api/outdoor/sync` | Trigger immediate weather sync |
| `GET` | `/api/comparison` | Indoor vs. outdoor diff, heat index & comfort |
| `GET` | `/api/history` | Combined historical points (`?date=YYYY-MM-DD`) |
| `GET` | `/api/history/dates` | Available dates with recorded data |
| `GET` | `/api/alerts` | Recent threshold advisories |
| `PUT` | `/api/alerts/thresholds/{param}` | Update min/max threshold |
| `GET` | `/api/sync/backup` | Export database JSON snapshot |
| `POST` | `/api/sync/restore` | Restore database from snapshot |

---

## Deployment

The root `render.yaml` defines a Render web service targeting `environmental_monitoring_platform/backend`. Push to `main` to trigger an automatic deploy.

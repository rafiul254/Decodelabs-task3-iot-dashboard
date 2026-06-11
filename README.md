<div align="center">

# 📊 Task 3 — IoT Data Monitoring Dashboard

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4-FF6384?style=flat&logo=chart.js&logoColor=white)](https://chartjs.org)
[![Internship](https://img.shields.io/badge/Decodelabs-IoT%20Internship-2ea44f?style=flat)](https://www.decodelabs.tech)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)](LICENSE)

**Decodelabs IoT Internship Program**

> A real-time IoT monitoring dashboard built with Flask and Chart.js.  
> Displays live sensor readings with auto-refreshing charts,  
> statistics panel, and automation event log — no page reload needed.

</div>

---

## 📌 Goal

> *"Create a simple dashboard to display IoT data."*

This project fulfils all Task 3 requirements with a professional dark-themed web dashboard
that polls sensor data every 2 seconds and renders dual-axis Chart.js graphs in real time.

---

## 📸 Dashboard Preview

| Live Sensor Charts | Automation Event Log |
|:-:|:-:|
| ![Charts](assets/dashboard_charts.png) | ![Events](assets/dashboard_events.png) |

---

## ✅ Requirements Coverage

| Requirement | Implementation |
|-------------|---------------|
| Show sensor readings visually | Live metric cards — temp, humidity, motion, heat index |
| Update data periodically | Auto-refresh every 2 seconds via REST API polling |
| Use charts or tables | Chart.js dual-axis line chart + statistics table |

---

## 📁 Files

```
task3-iot-dashboard/
│
├── app.py                  # Flask backend — REST API + template serving
├── sensor_simulator.py     # Sensor data source (Task 2 engine)
├── data_logger.py          # Data logging (CSV + JSON)
│
├── templates/
│   └── dashboard.html      # Live dashboard UI — Chart.js + CSS
│
├── assets/
│   ├── dashboard_charts.png   # Screenshot — charts view
│   └── dashboard_events.png   # Screenshot — events view
│
├── requirements.txt
└── README.md
```

---

## ✨ Key Features

| Feature | Detail |
|---------|--------|
| 📊 **Real-time charts** | Dual-axis Chart.js line chart (temp + humidity history) |
| ⚡ **Auto-refresh** | Polls `/api/current` every 2 seconds — no manual reload |
| 🎴 **Metric cards** | Temperature, Humidity, Motion, Heat Index, Comfort Level |
| 📈 **Stats panel** | Live Avg / Max / Min over last 100 readings |
| 📋 **Event log** | Color-coded automation events (INFO / WARNING / CRITICAL) |
| 🌑 **Dark UI** | Professional dark-themed dashboard design |
| 🔌 **Hardware status** | Shows ESP32 connection status (connected / simulation mode) |

---

## 🔗 API Endpoints

| Endpoint | Method | Returns |
|----------|--------|---------|
| `/` | GET | Live web dashboard |
| `/api/current` | GET | Latest single sensor reading |
| `/api/history` | GET | Last 50 readings (JSON array) |
| `/api/stats` | GET | Avg, Max, Min, Motion count |
| `/api/events` | GET | Recent automation events |
| `/api/hardware` | GET | ESP32 connection status |

---

## ⚙️ Installation & Run

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Start the dashboard:**
```bash
python app.py
```

**Open in browser:**
```
http://localhost:5000
```

The dashboard starts updating automatically. Sensor data appears within 2–3 seconds.

---

## 🏗️ How It Works

```
Background thread (every 2s)
       ↓
  sensor_simulator.py
  generates new reading
       ↓
  data_logger.py
  saves to CSV + JSON
       ↓
  Flask REST API
  /api/current, /api/history
       ↓
  dashboard.html
  JS polling → Chart.js update
  (no page reload needed)
```

---

## 👨‍💻 Author

**Rafi Ul Islam**  
2nd Year — IoT & Robotics Engineering  
University of Frontier Technology, Bangladesh (UFTB) · Student ID: 2301012

[![GitHub](https://img.shields.io/badge/GitHub-rafiul254-181717?style=flat&logo=github)](https://github.com/rafiul254)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/rafiul-islam-25sep92004)

---

<div align="center">

*Part of the **Decodelabs IoT Internship Program** — Task 3 of 3*

</div>

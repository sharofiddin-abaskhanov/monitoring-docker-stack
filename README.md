# 🚀 DevOps Monitoring Stack (Docker Compose)

This project demonstrates a complete monitoring system using **Prometheus, Node Exporter, Alertmanager, and Grafana**, all orchestrated with **Docker Compose**.

It is designed to simulate a real-world DevOps monitoring setup with alerting and visualization.

---

## 📌 Stack Components

* **Prometheus** – Metrics collection and storage
* **Node Exporter** – System metrics (CPU, RAM, Disk)
* **Alertmanager** – Alert handling and routing
* **Grafana** – Visualization and dashboards
* **Telegram Bot** – Alert notifications

---

## 🧱 Architecture

```
Node Exporter → Prometheus → Alertmanager → Telegram
                           ↓
                        Grafana
```

---

## 📂 Project Structure

```
.
├── docker-compose.yml
├── prometheus.yml
├── alert.rules.yml
├── alertmanager.yml
├── screenshots/
│   ├── grafana-dashboard.png
│   └── telegram-alert.png
└── README.md
```

---

## ⚙️ How to Run

### 1. Clone repository

```bash
git clone git@github.com:sharofiddin-abaskhanov/monitoring-docker-stack.git
cd monitoring-docker-stack
```

### 2. Start services

```bash
docker-compose up -d
```

### 3. Check containers

```bash
docker ps
```

---

## 🌐 Access Services

| Service       | URL                   |
| ------------- | --------------------- |
| Grafana       | http://localhost:3000 |
| Prometheus    | http://localhost:9090 |
| Alertmanager  | http://localhost:9093 |
| Node Exporter | http://localhost:9100 |

---

## 🔐 Grafana Login

```
Username: admin
Password: admin
```

---

## 📊 Features

* Real-time system monitoring
* Custom alert rules
* Telegram alert integration
* Containerized deployment
* Easy scalability via Docker Compose

---

## 📸 Screenshots

### Grafana Dashboard

![Grafana](screenshots/grafana-dashboard.png)

### Telegram Alerts

![Telegram](screenshots/telegram-alert.png)

---

## 🚧 Future Improvements

* Add `.env` support
* Add persistent volumes for Prometheus
* Add Grafana provisioning
* Add CI/CD pipeline (GitHub Actions)
* Improve security (auth, secrets)

---

## 🧠 What I Learned

* Monitoring stack architecture
* Prometheus configuration (scrape + rules)
* Alertmanager routing
* Docker Compose orchestration
* Service-to-service networking
* DevOps project structuring

---

## 👨‍💻 Author

**Sharofiddin Abaskhanov**

---

## ⭐️ If you like this project

Give it a star on GitHub ⭐

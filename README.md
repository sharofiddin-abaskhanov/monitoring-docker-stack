# Monitoring Stack (Prometheus + Alertmanager + Grafana)

## 📌 Overview

This project implements a full monitoring pipeline with alerting and Telegram notifications.

## 🧱 Architecture

Node Exporter → Prometheus → Alertmanager → Telegram
Grafana → Visualization

## 🚨 Features

* Host monitoring (CPU, RAM, uptime)
* Alerting system (InstanceDown)
* Telegram integration
* Alert lifecycle: pending → firing → resolved

## 🧪 Testing

* Simulated failure by stopping node-exporter
* Verified alert delivery to Telegram
* Verified recovery (resolved alerts)

## 🚀 Run

```bash
docker-compose up -d
```

## 📊 Access

* Prometheus: http://localhost:9090
* Grafana: http://localhost:3000
* Alertmanager: http://localhost:9093

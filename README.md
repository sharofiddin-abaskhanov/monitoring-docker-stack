DevOps Monitoring Stack (Docker)

Overview

This project is a containerized monitoring system built Docker Compose.

Technologies:

-Prometheus
-Grafana
-Alertmanager
-Node Exporter
-Telegram Bot Alerts

Architecture:

Node Exporter-->Prometheus-->Alertmanager-->Grafana-->Telegram

HOW TO RUN:

docker-compose up -d

Access:

--Prometheus:http://localhost:9090
--Grafana:http://localhost:3001
--Alertmanager:http://localhost:9093

Features:

-Real-time monitoring
-Alerting system
-Telegram notifications
-Dockerized deployment

Screenshots:

![Grafana Dashboard](screenshots/grafana-dashboard.png)
![Telegram Alert](screenshots/telegram-alert.png)


What I Leaarned:

-Monitoring system design
-Docker Compose
-Container networking
-Alert system integration

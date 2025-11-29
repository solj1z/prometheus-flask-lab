# 🐍 Python Flask Observability Demo

A containerized Python Flask application instrumented with Prometheus metrics, deployed on AWS EC2.

## 🚀 Overview
This project demonstrates the fundamentals of **Observability**. It involves a Python web application that exposes real-time metrics (latency, request count, status codes) to be scraped by a Prometheus server.

## 🛠️ Tech Stack
* **Application:** Python 3.8, Flask
* **Instrumentation:** `prometheus-flask-exporter` (Middleware approach)
* **Containerization:** Docker
* **Infrastructure:** AWS EC2

## 📂 Project Structure
* `app.py`: The main Flask application with automatic metric instrumentation.
* `Dockerfile`: Configuration to build the lightweight Python image.

## ⚙️ How to Run

```bash
docker build -t python-prometheus-app .
docker run -d -p 5000:5000 python-prometheus-app
```

## 📊 Prometheus Configuration

To scrape this target, add the following to your prometheus.yml:
```
scrape_configs:
  - job_name: "Python-App"
    static_configs:
      - targets: ["<YOUR_EC2_IP>:5000"]
```


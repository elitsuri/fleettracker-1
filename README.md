# FleetTracker

> Vehicle fleet tracker with GPS, telemetry, and geofencing

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C++, MQTT, InfluxDB, CMake

## 🏗️ Architecture
Backend service with C++, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/fleettracker
cd fleettracker

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```

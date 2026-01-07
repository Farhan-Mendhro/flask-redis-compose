# 🐍 Flask + Redis Visit Counter

A simple web application demonstrating Docker Compose with multi-container orchestration. This app tracks page visits using Flask and Redis.

---

## 🎯 Project Overview

This project showcases:
- Multi-container application with Docker Compose
- Communication between containers (Flask app → Redis)
- Service dependencies management
- Basic volume usage for data persistence

---

## 🛠️ Technologies Used

- **Python Flask** - Web framework
- **Redis** - In-memory data store for visit counting
- **Docker & Docker Compose** - Containerization and orchestration

---

## 📂 Project Structure
```
flask-redis-compose/
├── app.py                # Flask application
├── requirements.txt      # Python dependencies
├── Dockerfile           # Container configuration for Flask app
├── docker-compose.yml   # Multi-container orchestration
└── README.md           # This file
```

---

## 🚀 How to Run

### Prerequisites
- Docker installed
- Docker Compose installed

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/Farhan-Mendhro/flask-redis-compose.git
cd flask-redis-compose
```

2. **Start the application**
```bash
docker-compose up --build
```

3. **Access the application**
```
Open browser: http://localhost:5000
```

4. **See the magic!**
- Refresh the page multiple times
- Watch the visit counter increase
- Redis stores the count in memory

---

## 📋 Docker Compose Configuration
```yaml
services:
  web:        # Flask application
  redis:      # Redis cache
```

**Key Features:**
- ✅ Automatic service discovery (Flask connects to Redis using hostname)
- ✅ Dependency management (web depends on redis)
- ✅ Port mapping (5000:5000)

---

## 🎓 What I Learned

Through this project, I gained hands-on experience with:

- Writing multi-service Docker Compose files
- Container-to-container communication using service names
- Managing service dependencies with `depends_on`
- Building custom images alongside using official images
- Environment-based configuration in containers

---

## 🔧 Useful Commands
```bash
# Start services in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Rebuild and start
docker-compose up --build

# Execute commands in running container
docker-compose exec web python --version
docker-compose exec redis redis-cli
```

---





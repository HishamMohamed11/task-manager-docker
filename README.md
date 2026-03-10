# 🚀 Task Manager - Dockerized Microservices Project

A **containerized Task Manager application** built with **Flask**, using **PostgreSQL** for data storage, **Redis** for caching, and **Nginx** as a reverse proxy.
The entire stack is orchestrated using **Docker Compose** to simulate a real-world DevOps architecture.

This project demonstrates how modern backend services can be containerized and deployed in a multi-service environment.

---

# 🏗 Architecture

Client requests flow through the system as follows:

Browser → Nginx → Flask Application → PostgreSQL
↘ Redis Cache

* **Nginx** handles incoming HTTP requests.
* **Flask** processes API requests.
* **PostgreSQL** stores task data.
* **Redis** caches frequently requested data.

---

# 🧰 Tech Stack

| Technology     | Purpose                       |
| -------------- | ----------------------------- |
| Flask          | Backend API                   |
| PostgreSQL     | Database                      |
| Redis          | Caching layer                 |
| Nginx          | Reverse proxy                 |
| Docker         | Containerization              |
| Docker Compose | Multi-container orchestration |

---

# 📂 Project Structure

```
task-manager
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── requirements.txt
├── flask_app.py
├── init.sql
│
├── nginx
│   └── default.conf
│
├── static
│   └── style.css
│
├── .env.example
└── README.md
```

---

# ⚙️ Environment Variables

Create a `.env` file based on `.env.example`.

Example:

```
POSTGRES_DB=taskmanager
POSTGRES_USER=taskuser
POSTGRES_PASSWORD=changeme
SECRET_KEY=changeme
```

---

# 🐳 Run the Application

Make sure **Docker** and **Docker Compose** are installed.

### 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/task-manager.git
cd task-manager
```

### 2️⃣ Create environment file

```
cp .env.example .env
```

### 3️⃣ Run the containers

```
docker compose up -d --build
```

### 4️⃣ Access the application

```
http://localhost
```

---

# 🔌 API Endpoints

### Health Check

```
GET /api/health
```

### Get All Tasks

```
GET /api/tasks
```

### Create Task

```
POST /api/tasks
```

Example request:

```
curl -X POST http://localhost/
```

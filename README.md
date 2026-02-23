```markdown
# React + Docker Playground 🚀

This repository demonstrates how to containerize and orchestrate multiple frontend applications using **Docker** and **Docker Compose**.  
It includes three different projects to showcase various frontend setups:

- **Vanilla JavaScript App** – a simple static app built with plain JS, HTML, and CSS.
- **React App** – a modern React application bootstrapped with Create React App.
- **Vite Project** – a fast development setup using Vite for React.

All three apps are containerized with Docker and orchestrated together using **Docker Compose**.  
This repo also explores **Compose Watch**, enabling live reloads and streamlined development inside containers.

---

## 📂 Project Structure

```
react-docker/
│
├── vanilla-js-app/       # Plain JavaScript project
├── react-app/            # React project (CRA)
├── vite-project/         # React + Vite project
│
├── docker-compose.yml    # Compose configuration for all apps
├── Dockerfile            # Base Dockerfile (can be customized per app)
└── README.md             # You are here!
```

---

## 🐳 Docker Setup

Each app is containerized using Docker. The general workflow:

1. **Dockerfile** defines the build steps for each app.
2. **Docker Compose** orchestrates multiple containers, one per app.
3. **Compose Watch** enables live reload during development.

### Example: Building and Running

```bash
# Build all services
docker compose build

# Start all apps
docker compose up

# Stop containers
docker compose down
```

---

## 🔄 Compose Watch

This repo leverages **Docker Compose Watch** to automatically rebuild and restart containers when source code changes.  
This makes development smoother by avoiding manual rebuilds.

```bash
docker compose watch
```

With this running, any changes in your local project files will trigger updates inside the container.

---

## 🌐 Accessing the Apps

Once containers are up, you can access each app via different ports:

- **Vanilla JS App** → `http://localhost:3001`
- **React App (CRA)** → `http://localhost:3002`
- **Vite Project** → `http://localhost:3003`

*(Ports can be configured in `docker-compose.yml`.)*

---

## ⚙️ Configuration Notes

- Each app has its own **Dockerfile** tailored to its build system.
- The `docker-compose.yml` file maps ports and volumes for development.
- Volumes are mounted to allow hot-reloading with Compose Watch.
- Environment variables can be added in `.env` for customization.

---

## 📖 Learning Goals

This repository is designed to help you:

- Understand how to containerize different frontend projects.
- Learn how to orchestrate multiple apps with Docker Compose.
- Explore **Compose Watch** for live development inside containers.
- Practice deploying frontend apps in isolated environments.

---

## 🚀 Future Improvements

- Add Nginx reverse proxy to route traffic to each app.
- Integrate CI/CD pipeline for automated builds.
- Deploy to cloud providers (AWS, Azure, GCP).
- Add production-ready optimizations (multi-stage builds, caching).

---

## 📝 Author

Created by [Shewale41](https://github.com/Shewale41).  
This repo is a practical exploration of Dockerized frontend workflows.

---

## 📌 License

This project is licensed under the MIT License – feel free to use, modify, and share!
```

# 🐳 Docker Notes for DevOps Engineers

## What is Docker?

Docker is an open-source containerization platform that packages applications and their dependencies into lightweight, portable containers. It ensures consistency across development, testing, and production environments.

### Benefits

* Faster Deployment
* Portability
* Resource Efficiency
* Isolation
* Easy Scaling
* Consistent Environments

---

# Docker Architecture

```text
Docker Client
      |
Docker Daemon
      |
Docker Images
      |
Docker Containers
      |
Docker Registry
```

---

# Docker Lifecycle

```text
Dockerfile
    ↓
Docker Image
    ↓
Docker Container
    ↓
Running Application
```

---

# Installation Verification

```bash
docker --version
docker info
docker version
```

---

# Docker Images

## List Images

```bash
docker images
```

## Pull Image

```bash
docker pull nginx
docker pull ubuntu:22.04
```

## Search Image

```bash
docker search nginx
```

## Remove Image

```bash
docker rmi <image_id>
```

---

# Docker Containers

## Run Container

```bash
docker run nginx
```

## Detached Mode

```bash
docker run -d nginx
```

## Port Mapping

```bash
docker run -d -p 8080:80 nginx
```

## Interactive Mode

```bash
docker run -it ubuntu bash
```

## List Containers

```bash
docker ps
docker ps -a
```

## Stop, Start & Restart

```bash
docker stop <container_id>
docker start <container_id>
docker restart <container_id>
```

## Delete Container

```bash
docker rm <container_id>
```

---

# Difference Between -it and -d

## Interactive Mode (-it)

```bash
docker run -it ubuntu bash
```

* Opens terminal inside container
* Used for troubleshooting

## Detached Mode (-d)

```bash
docker run -d nginx
```

* Runs in background
* Used for production workloads

---

# Docker Logs

```bash
docker logs <container_id>
docker logs -f <container_id>
docker logs --tail 100 <container_id>
```

---

# Execute Commands Inside Container

```bash
docker exec -it <container_id> bash
```

Example:

```bash
docker exec -it nginx bash
```

---

# Docker Networking

## List Networks

```bash
docker network ls
```

## Create Network

```bash
docker network create mynet
```

## Inspect Network

```bash
docker network inspect mynet
```

## Connect Container to Network

```bash
docker network connect mynet container_name
```

## Remove Network

```bash
docker network rm mynet
```

---

# Network Types

## Bridge Network

```bash
docker network create --driver bridge mynet
```

## Host Network

```bash
docker run --network host nginx
```

## None Network

```bash
docker run --network none nginx
```

---

# Docker Volumes

Used for persistent storage.

## Create Volume

```bash
docker volume create myvolume
```

## List Volumes

```bash
docker volume ls
```

## Mount Volume

```bash
docker run -d -v myvolume:/usr/share/nginx/html nginx
```

## Inspect Volume

```bash
docker volume inspect myvolume
```

---

# Bind Mounts

```bash
docker run -d -v /home/user/app:/app nginx
```

## Volume vs Bind Mount

| Volume                 | Bind Mount         |
| ---------------------- | ------------------ |
| Managed by Docker      | Managed by Host OS |
| Portable               | Less Portable      |
| Production Recommended | Mainly Development |

---

# Dockerfile

## Sample Dockerfile

```dockerfile
FROM openjdk:22-jdk

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

CMD ["java","-jar","app.jar"]
```

---

# Dockerfile Instructions

| Instruction | Purpose               |
| ----------- | --------------------- |
| FROM        | Base Image            |
| RUN         | Execute Commands      |
| COPY        | Copy Files            |
| ADD         | Copy Files / URLs     |
| WORKDIR     | Set Working Directory |
| ENV         | Environment Variables |
| EXPOSE      | Expose Port           |
| CMD         | Default Command       |
| ENTRYPOINT  | Fixed Command         |

---

# Build Docker Image

```bash
docker build -t java-app .
```

Specify Dockerfile:

```bash
docker build -t java-app -f Dockerfile .
```

---

# Tag & Push Image

```bash
docker tag java-app:latest username/java-app:v1

docker login

docker push username/java-app:v1
```

---

# Docker Compose

## Sample docker-compose.yml

```yaml
services:
  app:
    image: java-app
    ports:
      - "8080:8080"

  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
```

## Commands

```bash
docker compose up -d
docker compose down
docker compose logs -f
docker compose restart
```

---

# Resource Monitoring

```bash
docker stats
docker stats <container_name>
```

---

# Container Inspection

```bash
docker inspect <container_name>
```

Get Container IP:

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_name>
```

---

# Cleanup Commands

## Remove Stopped Containers

```bash
docker container prune
```

## Remove Unused Images

```bash
docker image prune
```

## Remove Unused Volumes

```bash
docker volume prune
```

## Remove Everything Unused

```bash
docker system prune -a
```

---

# Save & Load Images

## Save Image

```bash
docker save -o java-app.tar java-app
```

## Load Image

```bash
docker load -i java-app.tar
```

---

# Copy Files

## Container → Host

```bash
docker cp container:/app/log.txt .
```

## Host → Container

```bash
docker cp test.txt container:/app/
```

---

# Health Check

```dockerfile
HEALTHCHECK CMD curl --fail http://localhost:8080 || exit 1
```

---

# Multi-Stage Build

```dockerfile
FROM maven:3.9 AS build

WORKDIR /app

COPY . .

RUN mvn clean package

FROM openjdk:22-jdk

COPY --from=build /app/target/*.jar app.jar

CMD ["java","-jar","app.jar"]
```

### Advantages

* Smaller Images
* Better Security
* Faster Deployments

---

# Common Interview Questions

## Difference Between Image and Container

| Image     | Container        |
| --------- | ---------------- |
| Template  | Running Instance |
| Read-only | Read/Write       |

---

## CMD vs ENTRYPOINT

### CMD

```dockerfile
CMD ["java","-jar","app.jar"]
```

Can be overridden.

### ENTRYPOINT

```dockerfile
ENTRYPOINT ["java","-jar","app.jar"]
```

Difficult to override.

---

## COPY vs ADD

### COPY

```dockerfile
COPY file.txt /app/
```

### ADD

```dockerfile
ADD https://example.com/file.zip /app/
```

Supports URLs and automatic tar extraction.

---

## Docker vs Virtual Machine

| Docker             | VM             |
| ------------------ | -------------- |
| Shares Host Kernel | Own Kernel     |
| Lightweight        | Heavy          |
| Fast Startup       | Slow Startup   |
| Less Resources     | More Resources |

---

# Most Frequently Used Commands

```bash
docker ps
docker images
docker logs -f <container>
docker exec -it <container> bash
docker stats
docker inspect <container>
docker compose up -d
docker compose down
docker container prune
docker system prune -a
```

---

# Quick Interview Definition

> Docker is an open-source containerization platform that packages applications and their dependencies into lightweight, portable containers, enabling consistent deployment across development, testing, and production environments.


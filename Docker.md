# Docker Notes

---

## Dockerfile - Node.js (backend)

```dockerfile
FROM node:18

WORKDIR /app        # working directory inside container

COPY package*.json ./   # copy only package file first

RUN npm install     # install dependencies

COPY . .            # copy full project

EXPOSE 3000         # app runs on this port

CMD ["node", "index.js"]   # start the app
```

---

## Dockerfile - Python (Flask / Django)

```dockerfile
FROM python:3.10

WORKDIR /app

COPY requirements.txt ./

RUN pip install -r requirements.txt    # install dependencies

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## Dockerfile - Java (Spring Boot JAR)

```dockerfile
FROM openjdk:11

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

---

## Docker Compose File

> `version: "3.8"` → docker compose file version

```yaml
version: "3.8"

services:       # all containers are defined here

  frontend:     # name of the service / container
    build: ./frontend       # build image from /frontend folder
    container_name: frontend
    ports:
      - "3001:3000"
    depends_on:
      - backend             # starts after backend is ready
    networks:
      - app-network         # container connects to this network

  backend:
    build: ./backend
    container_name: backend
    ports:
      - "3000:3000"
    depends_on:
      - db
      - redis               # starts after db and redis are ready
    env_file:
      - .env                # load environment variables like passwords
    networks:
      - app-network

  db:
    image: mysql:8
    container_name: mysql-db
    restart: always         # auto restart if container crashes
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_PASSWORD}
      - MYSQL_DATABASE=${DB_NAME}
    volumes:
      - db-data:/var/lib/mysql    # data is saved even if container is deleted
    networks:
      - app-network

  redis:
    image: redis
    container_name: redis-cache   # caching tool
    ports:
      - "6379:6379"
    networks:
      - app-network

volumes:
  db-data:              # stores db data

networks:
  app-network:          # all containers share this network
```

---

## MongoDB

> - Stores data as JSON
> - More flexible structure

```yaml
services:
  mongo:
    image: mongo
    container_name: mongo-db
    restart: always
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

---

## PostgreSQL

```yaml
services:
  db:
    image: postgres:15
    container_name: postgres-db
    restart: always
    environment:
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=1234
      - POSTGRES_DB=mydb
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

---

## MySQL

```yaml
services:
  db:
    image: mysql:8
    container_name: mysql-db
    restart: always         # auto restart if container crashes
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_PASSWORD}
      - MYSQL_DATABASE=${DB_NAME}    # value comes from .env file
    volumes:
      - db-data:/var/lib/mysql       # data is saved if container crashes or is deleted
    networks:
      - app-network
```

---

## Redis *(caching tool)*

```yaml
services:
  redis:
    image: redis
    container_name: redis-cache
    ports:
      - "6379:6379"         # Redis default port
    networks:
      - app-network
```

---

## Volumes *(db data store)*

```yaml
volumes:
  db-data:
```

---

## Networks *(all containers in this network)*

```yaml
networks:
  app-network:
```

---

## Common Docker Commands

### Image Commands
```bash
docker build -t my-app .          # build image from current folder
docker build -t my-app:v1 .       # build with a version tag
docker images                      # list all images
docker rmi my-app                  # delete an image
docker pull node:18                # download image from Docker Hub
```

### Container Commands
```bash
docker run my-app                          # run a container
docker run -d my-app                       # run in background (detached mode)
docker run -p 3000:3000 my-app             # map port (host:container)
docker run -d -p 3000:3000 --name app my-app   # run with a custom name
docker run --env-file .env my-app          # run with env file

docker ps                          # list running containers
docker ps -a                       # list all containers (including stopped)
docker stop <container_id>         # stop a container
docker start <container_id>        # start a stopped container
docker restart <container_id>      # restart a container
docker rm <container_id>           # delete a container
docker rm -f <container_id>        # force delete (even if running)
```

### Logs & Exec Commands
```bash
docker logs <container_id>             # view container logs
docker logs -f <container_id>          # follow live logs
docker exec -it <container_id> bash    # go inside container (bash)
docker exec -it <container_id> sh      # use sh if bash is not available
```

### Cleanup Commands
```bash
docker system prune                # remove all unused data
docker volume prune                # remove unused volumes
docker network prune               # remove unused networks
```

---

## Docker Compose Commands

```bash
docker compose up                  # start all services
docker compose up -d               # start in background (detached)
docker compose up --build          # build first, then start
docker compose down                # stop and remove all containers
docker compose down -v             # also delete volumes

docker compose ps                  # list running compose containers
docker compose logs                # view logs of all services
docker compose logs -f backend     # follow logs of a specific service
docker compose exec backend bash   # go inside a specific container

docker compose build               # only build, do not start
docker compose restart             # restart all services
docker compose stop                # stop containers (do not delete)
```

---

## Docker Networking Explanation

By default, containers cannot talk to each other — that is why we use **networks**.

### Network Types

| Type | Description |
|------|-------------|
| `bridge` | Default network. Containers on the same host can connect |
| `host` | Container uses the host machine's network directly |
| `none` | No network — completely isolated |
| `custom` | Create your own network — containers connect using name |

### Custom Network Example
```yaml
networks:
  app-network:
    driver: bridge    # default driver
```

### Key Points
- Containers on the **same network** can reach each other using **container name** (no IP needed)
- Example: backend connects to database using `db:5432` — not `localhost:5432`
- `depends_on` makes sure one service starts before another

```yaml
# Example: backend connects to db by name
services:
  backend:
    networks:
      - app-network
  db:
    networks:
      - app-network
# In backend code: DB_HOST=db (not localhost)
```

---

## Volume Types Detail

Volumes are used to **persist data** — even if a container is deleted, data stays safe.

### 3 Types of Volumes

#### 1. Named Volume *(Recommended)*
```yaml
services:
  db:
    volumes:
      - db-data:/var/lib/mysql    # Docker manages the storage

volumes:
  db-data:                        # declare once at the bottom
```
- Docker manages it automatically
- Data stays safe even after container is deleted
- Best choice for databases

#### 2. Bind Mount
```yaml
volumes:
  - ./local-folder:/app       # maps a host folder into the container
```
- Uses an actual folder from your host machine
- Useful in development — live code changes reflect immediately
- `./` means current directory

#### 3. Anonymous Volume
```yaml
volumes:
  - /app/node_modules         # only path, no name given
```
- Docker assigns a random name
- Data is lost when container is deleted
- Avoid using this mostly

### Quick Reference

| Type | Syntax | Use Case |
|------|--------|----------|
| Named | `db-data:/var/lib/mysql` | Database data |
| Bind Mount | `./code:/app` | Development |
| Anonymous | `/app/node_modules` | Temporary data |

---

## Environment Variables (.env) Guide

### What is a .env file?
Instead of writing sensitive info (passwords, API keys) directly in code, we store them in a `.env` file.

### .env File Example
```env
DB_PASSWORD=mysecretpassword
DB_NAME=mydb
DB_USER=admin
JWT_SECRET=myjwtsecret123
PORT=3000
```

### How to use in Docker Compose

#### Method 1 — `env_file` (load entire file)
```yaml
services:
  backend:
    env_file:
      - .env          # all variables will be loaded
```

#### Method 2 — `environment` with `${}` (use specific variables)
```yaml
services:
  db:
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_PASSWORD}   # value comes from .env
      - MYSQL_DATABASE=${DB_NAME}
```

#### Method 3 — Hardcode (avoid in production!)
```yaml
environment:
  - POSTGRES_PASSWORD=1234   # ❌ never do this for passwords
```

### Important Rules
- Always add `.env` to **`.gitignore`** — do not push it to GitHub!
- Create a `.env.example` file with empty values — so teammates know what variables are needed
- In production, set environment variables directly on the server

```bash
# Add this to .gitignore
.env
```

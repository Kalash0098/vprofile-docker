# Vprofile

A Java web application built with Spring MVC, Spring Security, and Spring Data JPA, fully containerized with Docker for local development and deployment.

---

## Tech Stack

| Layer            | Technology       |
|-------------------|------------------|
| Application        | Spring MVC, Spring Security, Spring Data JPA |
| View Layer          | JSP |
| Build Tool          | Maven |
| Application Server  | Tomcat |
| Database            | MySQL 8 |
| Caching             | Memcached |
| Messaging           | RabbitMQ |
| Search              | ElasticSearch |
| Containerization    | Docker, Docker Compose |

---

## Prerequisites

To run this project you only need:

- Docker
- Docker Compose

(No local installation of Java, Maven, Tomcat, or MySQL is required — everything runs in containers.)

---

## Project Architecture

The application is split into five containerized services:

| Service       | Image                          | Port    | Description |
|----------------|----------------------------------|---------|-------------|
| `vproapp`      | `kalash655/vprofileapp`          | 8080    | Java web app running on Tomcat |
| `vprodb`       | `kalash655/vprofiledb`           | 3306    | MySQL database |
| `vproweb`      | `kalash655/vprofileweb`          | 80      | Web/reverse proxy layer |
| `vprocache01`  | `memcached` (official image)     | 11211   | Caching layer |
| `vpromq01`     | `rabbitmq` (official image)      | 5672    | Message broker |

Custom Dockerfiles for `vprodb`, `vproapp`, and `vproweb` live under the `Docker-files/` directory. `vprocache01` and `vpromq01` use pre-built official images pulled directly from Docker Hub.

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Kalash0098/vprofile.git
cd vprofile
```

### 2. Build the images
```bash
docker compose build
```

### 3. Start all services
```bash
docker compose up -d
```

### 4. Access the application
Once all containers are running, open:
```
http://localhost
```

### 5. Stop the application
```bash
docker compose down
```

---

## Database Setup

The application uses a MySQL dump to seed initial data.

- Dump file location: `src/main/resources/db_backup.sql`
- Import manually (if needed outside of the container's auto-init):
```bash
mysql -u <user_name> -p accounts < db_backup.sql
```

---

## Notes

- Data persists across container restarts using named Docker volumes: `vprodbdata` (database) and `vproappdata` (app deployment).
- All services communicate over Docker's default network, using service names (e.g. `vprodb`, `vprocache01`) as hostnames.
- To rebuild after making changes to a Dockerfile:
```bash
docker compose build <service_name>
docker compose up -d
```

---

## Author

Built and containerized by [Kalash](https://github.com/Kalash0098) as part of a hands-on DevOps learning project.
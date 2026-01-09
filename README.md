

# ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat\&logo=docker\&logoColor=white) VProfile Microservices Dockerized Application

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

This repository contains the **Dockerized setup of the VProfile application**, including the backend, database, caching, messaging, and web layers. It uses **multi-stage Docker builds** for a secure and lightweight backend image, and Docker Compose for orchestrating all services.

---

## **Project Overview**

The project consists of the following components:

<img width="1536" height="1024" alt="ChatGPT Image Jan 9, 2026, 05_17_03 PM" src="https://github.com/user-attachments/assets/1bf727e7-a255-4133-9126-2324aea807a5" />


| Component   | Technology            | Description                                                       |
| ----------- | --------------------- | ----------------------------------------------------------------- |
| Backend App | Java, Maven, Tomcat 9 | Multi-stage Docker build for a secure, lightweight WAR deployment |
| Database    | MySQL 8.0             | Preloaded with `accounts` schema using `db_backup.sql`            |
| Web Layer   | Nginx                 | Reverse proxy/load balancer for routing traffic to backend        |
| Cache       | Memcached             | In-memory caching service                                         |
| Messaging   | RabbitMQ              | Messaging and queue service                                       |

---

## **Folder Structure**

```
microservices-vprofile/
├── app/          # Backend Dockerfile & source
├── db/           # MySQL Dockerfile & initialization SQL
├── webapp/       # Nginx Dockerfile & configuration
├── docker-compose.yml
└── README.md
```

---

## **Setup & Usage**

### **1️⃣ Backend Application (Multi-Stage Dockerfile)**

**Dockerfile (app/Dockerfile)**

```dockerfile
FROM eclipse-temurin:11 AS build_image
RUN apt update && apt install -y maven git
RUN git clone https://github.com/devopshydclub/vprofile-project.git
RUN cd vprofile-project && git checkout docker && mvn install

FROM tomcat:9-jre11
LABEL "Project"="VProfile"
RUN rm -rf /usr/local/tomcat/webapps/*
COPY --from=build_image vprofile-project/target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
CMD ["catalina.sh", "run"]
```

**Build & Test App Image**

```bash
docker build -t myapp_backend:v1 ./app
docker run -p 8080:8080 myapp_backend:v1
```

**Push to DockerHub**

```bash
docker tag myapp_backend:v1 mteleb6464/myapp_backend:v1
docker push mteleb6464/myapp_backend:v1
```

---

### **2️⃣ Database (MySQL)**

**Dockerfile (db/Dockerfile)**

```dockerfile
FROM mysql:8.0.33
LABEL "Project"="VProfile"
ENV MYSQL_ROOT_PASSWORD="vprodbpass"
ENV MYSQL_DATABASE="accounts"
ADD db_backup.sql docker-entrypoint-initdb.d/db_backup.sql
```

**Build & Test Database**

```bash
docker build -t myapp_db:v1 ./db
docker run -p 3306:3306 myapp_db:v1
```

**Push to DockerHub**

```bash
docker tag myapp_db:v1 mteleb6464/myapp_db:v1
docker push mteleb6464/myapp_db:v1
```

---

### **3️⃣ Web Layer (Nginx)**

**Configuration (webapp/nginvproapp.conf)**

```nginx
upstream vproapp {
 server vproapp:8080;
}
server {
  listen 80;
  location / {
    proxy_pass http://vproapp;
  }
}
```

**Dockerfile (webapp/Dockerfile)**

```dockerfile
FROM nginx
LABEL "Project"="VProfile"
RUN rm -rf /etc/nginx/conf.d/default.conf
COPY nginvproapp.conf /etc/nginx/conf.d/vproapp.conf
```

**Build & Test Web Image**

```bash
docker build -t vprofileweb ./webapp
docker run -p 80:80 vprofileweb
```

**Push to DockerHub**

```bash
docker tag vprofileweb mteleb6464/vprofileweb:v1
docker push mteleb6464/vprofileweb:v1
```

---

### **4️⃣ Docker Compose**

**docker-compose.yml**

```yaml
version: '3.8'
services:
  vprodb:
    image: mteleb6464/myapp_db:v1
    container_name: vprodb
    ports:
      - "3306:3306"
    volumes:
      - vprodbdata:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=vprodbpass

  vprocache01:
    image: memcached
    ports:
      - "11211:11211"
    depends_on:
      - vprodb

  vpromq01:
    image: rabbitmq
    ports:
      - "15672:15672"
    environment:
      - RABBITMQ_DEFAULT_USER=guest
      - RABBITMQ_DEFAULT_PASS=guest

  vproapp:
    image: mteleb6464/myapp_backend:v1
    container_name: vproapp
    ports:
      - "8080:8080"
    volumes:
      - vproappdata:/usr/local/tomcat/webapps
    depends_on:
      - vprodb

  vproweb:
    image: mteleb6464/vprofileweb:v1
    build:
      context: ./webapp
    container_name: vproweb
    ports:
      - "80:80"
    depends_on:
      - vproapp

volumes:
   vprodbdata: {}
   vproappdata: {}
```

**Run All Services**

```bash
docker-compose up -d
```

> ⚠️ If port 8080 is already in use, change it in `docker-compose.yml` to another port.

---

### **5️⃣ Advantages of Multi-Stage Dockerfile**

* Smaller final image size
* Excludes build tools, improving security

---

### **6️⃣ Notes**

* Ensure **Docker** and **Docker Compose** are installed.
* Test each image individually before using Docker Compose.
* Push all images to DockerHub or a local registry for deployment.

---

### **7️⃣ Service Reference Table**

| Service Name    | Image                         | Ports         | Volumes                                 | Dependencies |
| --------------- | ----------------------------- | ------------- | --------------------------------------- | ------------ |
| **vprodb**      | `mteleb6464/myapp_db:v1`      | `3306:3306`   | `vprodbdata:/var/lib/mysql`             | -            |
| **vprocache01** | `memcached`                   | `11211:11211` | -                                       | `vprodb`     |
| **vpromq01**    | `rabbitmq`                    | `15672:15672` | -                                       | -            |
| **vproapp**     | `mteleb6464/myapp_backend:v1` | `8080:8080`   | `vproappdata:/usr/local/tomcat/webapps` | `vprodb`     |
| **vproweb**     | `mteleb6464/vprofileweb:v1`   | `80:80`       | -                                       | `vproapp`    |

**Volumes:**

| Volume Name   | Purpose                            |
| ------------- | ---------------------------------- |
| `vprodbdata`  | Persistent MySQL database storage  |
| `vproappdata` | Persistent web application storage |

---

### **8️⃣ References**

* [Docker Official Documentation](https://docs.docker.com/)
* [Docker Compose Documentation](https://docs.docker.com/compose/)

---
Final Result 

<img width="975" height="517" alt="image" src="https://github.com/user-attachments/assets/ca53f06a-d51e-47b0-b22c-e46334638c1c" />

<img width="975" height="521" alt="image" src="https://github.com/user-attachments/assets/e7df5559-af82-4bb1-baac-15a2a063e9cc" />

<img width="975" height="517" alt="image" src="https://github.com/user-attachments/assets/cbe869b4-ec5a-439e-afe9-6ed7ee087189" />

<img width="975" height="516" alt="image" src="https://github.com/user-attachments/assets/bc46c9cb-6a0d-4ac9-a837-cdd454dbb151" />

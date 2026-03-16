# Task Manager API

REST API built with Java Spring Boot and MySQL.

## Tech Stack
- Java 25
- Spring Boot 4
- Spring Data JPA
- MySQL 8
- Maven

## Features
- Create, read, update and delete tasks
- REST API with JSON responses
- Connected to Angular frontend

## Getting Started

### Requirements
- Java 25
- MySQL 8

### Database setup
```sql
CREATE DATABASE taskmanager;
```

### Configuration
Edit `src/main/resources/application.properties` with your MySQL credentials.

### Run
```bash
./mvnw spring-boot:run
```

API runs on `http://localhost:8080`

## Frontend
[taskmanager-frontend](https://github.com/tarikzk/taskmanager-frontend)
```

Guarda, y luego en la terminal del backend:
```
git add .
git commit -m "Add README"
git push
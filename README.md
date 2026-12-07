# UniClub

![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot) ![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite) ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap) ![Kafka](https://img.shields.io/badge/Apache%20Kafka-8.3.1-231F20?logo=apachekafka) ![License](https://img.shields.io/badge/License-MIT-blue.svg)

UniClub is an online clothing shop built as a multi-page web application. The frontend serves the storefront and account pages, a Spring Boot backend provides catalog, authentication, checkout and order APIs, and a separate Spring Boot consumer sends registration and order confirmation emails from Kafka events.

> This workspace keeps the three components in `Java-BC12-capstone-FE/`, `Java-BC12-capstone-BE/`, and `Java-BC12-capstone-mail-notification-service/`.

## System Architecture

```mermaid
flowchart LR
  U[Customer] --> FE[Frontend\nVite + HTML/CSS/JS]
  FE <--> API[Backend REST API\nSpring Boot]
  API <--> DB[(MySQL)]
  API <--> R[(Redis)]
  API --> O[Outbox publisher]
  O --> K[Kafka]
  K --> M[Mail notification service\nKafka consumer]
  M --> SMTP[SMTP provider]
```

The frontend calls the backend over HTTP. The backend persists commerce data in MySQL, uses Redis for session/cache functions, and publishes asynchronous events to Kafka (including the `order.payment` topic). The mail service consumes `user_registration_email` and `order.payment` and sends email over SMTP. The backend's scheduled outbox publisher retries pending events.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | Vanilla HTML5, CSS3, JavaScript, Vite, Bootstrap 5, jQuery, Swiper, Iconify |
| Backend | Java 21, Spring Boot 4.1, Spring Data JPA, Spring Security, JWT |
| Data and messaging | MySQL 9.5, Redis 8.8, Apache Kafka (Confluent 8.3.1) |
| Mail | Spring Boot, Spring Kafka, Spring Mail, SMTP |
| Local infrastructure | Docker Compose, RedisInsight, Kafka UI |

## Infrastructure Services

Ports are host-side values from `backend/env.example` and can be changed in `backend/.env`.

| Service | Host port | Container port / address | Purpose |
| --- | ---: | --- | --- |
| MySQL | `3306` | `3306` | Relational database |
| Redis | `6379` | `6379` | Cache and session data |
| RedisInsight | `8082` | `5540` | Redis administration UI |
| Kafka client listener | `9094` | `9094` | Host applications connect to `localhost:9094` |
| Kafka broker listener | `9092` | `9092` | Compose network broker listener |
| Kafka controller | `9093` | `9093` | KRaft controller listener |
| Kafka UI | `8083` | `8080` | Kafka browser UI; login configured in `.env` |

## Quick Start

### Prerequisites

- Docker Desktop or Docker Engine with the Compose plugin
- JDK 21
- Node.js (see [frontend README](Java-BC12-capstone-FE/README.md)) and npm
- SMTP account/app password for sending mail

### Step 1: Start Infrastructure

From the backend directory, create a local `.env` based on `env.example`, set local database/Redis/Kafka UI credentials, build the MySQL image referenced by Compose, and start the containers:

```bash
cd Java-BC12-capstone-BE
cp env.example .env
# Set MYSQL_USER, MYSQL_PASSWORD, MYSQL_ROOT_PASSWORD, REDIS_PASSWORD,
# KAFKA_UI_USER and KAFKA_UI_PASSWORD in .env before starting.
./scripts/docker/build/mysql.sh
docker compose up -d
```

On Windows, use `scripts/docker/build/mysql.ps1` instead. Compose expects the image `java_bc12_capstone/mysql:1.0.0`; the build script creates it. Compose starts infrastructure only, not either Java application.

### Step 2: Run Backend

Set the database, Redis, payment and JWT values in `backend/.env` (the backend imports this file). Example placeholders:

```dotenv
APPLICATION_PORT=8080
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=uniclub
MYSQL_USER=your_mysql_user
MYSQL_PASSWORD=your_password_here
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_password_here
JWT_SECRET=your_base64_encoded_secret_here
VIETQR_BANK_ID=your_bank_id
VIETQR_ACCOUNT_NO=your_account_number
VIETQR_ACCOUNT_NAME=your_account_name
```

Configure the producer bootstrap address in the backend Kafka producer configuration for local Compose (`localhost:9094`) if it differs. Then run:

```bash
./mvnw spring-boot:run
```

The API defaults to `http://localhost:8080`.

### Step 3: Run Mail Service

Set `MAIL_USERNAME` and `MAIL_APP_PASSWORD` in a local `.env` in the mail service directory. Configure the consumer bootstrap server as `localhost:9094` when running on the host (the current consumer config specifies this address). Start the service:

```bash
cd ../Java-BC12-capstone-mail-notification-service
./mvnw spring-boot:run
```

### Step 4: Run Frontend

```bash
cd ../Java-BC12-capstone-FE
npm install
npm run dev
```

The Vite config currently listens on port `3979`; to use the standard `5173` port, run `npm run dev -- --port 5173`. Set `VITE_API_URL` in the frontend `.env` to the backend URL (for example `http://localhost:8080`).

## Component Documentation

- [Frontend](Java-BC12-capstone-FE/README.md)
- [Backend](Java-BC12-capstone-BE/README.md)
- [Mail notification service](Java-BC12-capstone-mail-notification-service/README.md)

## Contributing

Issues and pull requests are welcome. Please describe the change, keep credentials out of commits, and include relevant verification steps in your pull request.

## License

No `LICENSE` file is currently present in this workspace. Add the intended license file before claiming a specific open-source license for the project.

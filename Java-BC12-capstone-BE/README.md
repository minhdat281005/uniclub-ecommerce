# UniClub Backend

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot) ![MySQL](https://img.shields.io/badge/MySQL-9.5-4479A1?logo=mysql) ![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)

Spring Boot REST API for the UniClub online store: catalog and filtering, JWT-backed accounts, checkout and order history, payments, image uploads and administrator account controls.

## Requirements

- JDK 21
- Docker Engine/Desktop with Docker Compose plugin for local infrastructure
- Maven is optional; the Maven Wrapper is included

## Project Structure

```text
.
├── compose.yml                 # MySQL, Redis, RedisInsight, Kafka and Kafka UI
├── docker/mysql/               # MySQL image, schema and seed data
├── env.example                 # Local infrastructure configuration template
├── scripts/                    # Image build, deployment and Kafka helpers
└── src/main/java/com/ndt/capstone/
    ├── config/                 # Security, Redis, Kafka and REST client config
    ├── controller/             # REST API controllers
    ├── dto/, payload/           # API request/response models
    ├── entity/, repository/     # Persistence model and data access
    ├── service/                 # Business operations and contracts
    ├── job/                     # Scheduled outbox and order jobs
    ├── filter/                  # JWT request filter
    └── exception/               # API exception handling
```

## Start Local Dependencies

Compose reads `.env` from this directory. Copy the template, supply local credentials, build the custom MySQL image expected by Compose, then start the containers:

```bash
cp env.example .env
# Fill MYSQL_USER, MYSQL_PASSWORD, MYSQL_ROOT_PASSWORD, REDIS_PASSWORD,
# KAFKA_UI_USER and KAFKA_UI_PASSWORD with local values.
./scripts/docker/build/mysql.sh
docker compose up -d
```

On Windows, run `scripts/docker/build/mysql.ps1`. The MySQL image initializes the `uniclub` schema and sample data. `compose.yml` starts the dependencies only, not this Spring Boot application.

## Configure and Run

The application imports an optional `.env` file from this directory. Example local settings (use real values only in your ignored `.env`):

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
DATA_ROOT=./data
UPLOAD_IMAGE_PATH=upload/images
DEFAULT_VARIANT_IMAGE_NAME=default_cloth.jpg
VIETQR_BANK_ID=your_bank_id
VIETQR_ACCOUNT_NO=your_account_number
VIETQR_ACCOUNT_NAME=your_account_name
```

The Kafka producer configuration must point to the host client listener (`localhost:9094`) for local execution. Keep the JWT signing key private and replace the example placeholder with a sufficiently strong secret. Never commit `.env`.

Run the API:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell use `./mvnw.cmd spring-boot:run`. With `APPLICATION_PORT=8080`, the API base URL is `http://localhost:8080`.

## API Endpoints

The routes below are mapped by the controllers. Most protected routes require `Authorization: Bearer <token>`; signup/signin and public catalog routes are available without a session. See `SecurityConfig` for access rules.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/signup` | Register an account |
| POST | `/auth/signin` | Sign in and obtain a token |
| POST | `/auth/signout` | Sign out the current token |
| GET | `/auth/check-session` | Check the current session |
| GET | `/product` | List products |
| GET | `/product/paging` | Paginated products |
| GET | `/product/filter` | Filter products with pagination |
| GET | `/product/{name}` | Product details |
| GET | `/product/search?name={name}` | Search products by name |
| POST | `/product/insert` | Create product (admin) |
| POST | `/product/variant/insert` | Add variant (multipart, admin) |
| GET | `/brand`, `/category`, `/color`, `/size`, `/tag` | Store taxonomy lists |
| GET | `/api/country` | Country list |
| GET | `/api/payment/methods` | Payment methods |
| POST | `/api/order/checkout` | Create/checkout an order |
| POST | `/api/order/confirm` | Confirm payment |
| GET | `/api/order/history` | Current user's paginated order history |
| GET | `/file/{filename}` | Retrieve an uploaded file |
| POST | `/file/upload` | Upload product image |
| POST | `/api/admin/account/lock/{id}` | Lock account (admin) |
| POST | `/api/admin/account/unlock/{id}` | Unlock account (admin) |

## Compose Port Reference

Host ports come from `.env`/`env.example`; change them there if a local port is occupied.

| Service | Default host port | Notes |
| --- | ---: | --- |
| MySQL | `3306` | Container port `3306` |
| Redis | `6379` | Container port `6379`; password required |
| RedisInsight | `8082` | Container port `5540` |
| Kafka broker listener | `9092` | Internal broker listener |
| Kafka controller | `9093` | KRaft controller; not an application client port |
| Kafka client listener | `9094` | Host applications use `localhost:9094` |
| Kafka UI | `8083` | Container port `8080`; login credentials from `.env` |

## Messaging

The scheduled `OutboxPublisherJob` checks pending outbox records every 15 seconds and publishes their stored topic and JSON payload through Kafka. The mail consumer handles `order.payment`; it also listens to `user_registration_email` for registration email addresses. See the sibling mail service README for payload details.

## License

No repository `LICENSE` file is currently present. Add the intended license file before redistributing under an open-source license.

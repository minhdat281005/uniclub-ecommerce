# UniClub Mail Notification Service

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot) ![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-Consumer-231F20?logo=apachekafka)

This Spring Boot service consumes registration and order events from Kafka and sends plain text email using Spring Mail and an SMTP server.

## Requirements

- JDK 21
- The Kafka broker started by the backend Compose project
- SMTP credentials that are allowed to send mail (for Gmail, use an app password)

## Configuration

The service imports an optional `.env` file from its working directory. Create one locally with:

```dotenv
MAIL_USERNAME=your_sender@example.com
MAIL_APP_PASSWORD=your_smtp_app_password_here
```

The current mail configuration uses `smtp.gmail.com:587` with SMTP authentication and STARTTLS. Do not commit `.env` or real SMTP credentials. To use another provider, update the SMTP host, port and TLS settings in `src/main/resources/application.yaml`.

Kafka consumers currently connect to `localhost:9094`, which is the host client listener in the backend Compose setup. If the service runs in a container on the Compose network, use the broker's internal address and port instead. The service listens on HTTP port `9090` by default; no HTTP API is required for event delivery.

## Kafka Topics and Message Formats

The consumer belongs to group `group-email` and listens to two topics:

| Topic | Value format | Behavior |
| --- | --- | --- |
| `user_registration_email` | Plain string containing the recipient email address | Sends a welcome message |
| `order.payment` | JSON object | Sends an order confirmation with customer, item, amount and delivery details |

The `order.payment` value is expected to contain fields matching this shape:

```json
{
  "orderId": 123,
  "customer": {
    "name": "Example Customer",
    "email": "customer@example.com",
    "phone": "+10000000000",
    "address": "123 Example Street",
    "town": "Example City",
    "country": "Example Country"
  },
  "totalAmount": "49.99",
  "orderDate": "2026-01-15",
  "estimatedDelivery": "2026-01-22",
  "paymentMethod": "Bank transfer",
  "items": [
    {
      "productName": "Example Shirt",
      "color": "Blue",
      "size": "M",
      "quantity": 1,
      "unitPrice": "49.99"
    }
  ]
}
```

Values are consumed as strings/numbers as shown. The current consumer parses required fields directly, so messages should include every listed top-level and nested field. Backend order events are written to an outbox and published asynchronously to Kafka.

## Run Locally

From this directory, configure `.env`, ensure Kafka is reachable at `localhost:9094`, and run:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell use `./mvnw.cmd spring-boot:run`.

## License

No repository `LICENSE` file is currently present. See the repository root before reusing this project.

# Tecnologias Utilizadas

## Linguagens e runtimes

- Java 21: Gateway, IAM, Patient-Clinical, Reporting e Backup.
- Python 3.12: AI Service ativo.
- TypeScript/JavaScript: frontend React.
- SQL: PostgreSQL e migrations Flyway.

## Backend Java

- Spring Boot 3.3.4;
- Spring WebFlux no Gateway;
- Spring Cloud Gateway;
- Spring Security Resource Server;
- Spring Data JPA/Hibernate;
- Spring AMQP;
- Spring Retry;
- Flyway;
- Actuator, Prometheus e OpenTelemetry;
- Thymeleaf/OpenPDF/HTML PDF;
- AWS S3 SDK para MinIO/S3;
- PostgreSQL JDBC.

## Backend Python

- FastAPI e Uvicorn;
- Pydantic 2;
- Motor/MongoDB;
- Redis asyncio;
- aio-pika;
- HTTPX;
- Tenacity;
- OpenTelemetry e Prometheus.

## Infraestrutura

- Docker e Docker Compose;
- PostgreSQL 15;
- MongoDB 7;
- Redis 7;
- RabbitMQ 3.13;
- MinIO;
- Prometheus, Grafana, Jaeger e OpenTelemetry Collector;
- Mailpit.

## Testes

- JUnit 5, Spring Boot Test, Mockito, AssertJ;
- Testcontainers para PostgreSQL, RabbitMQ, Redis e LocalStack/MinIO;
- Pytest, pytest-asyncio e pytest-cov;
- Vitest no frontend;
- Postman/Newman e scripts de smoke.

Arquivos-fonte: `pom.xml` de cada módulo Java, `backend-java/ai-service/requirements.txt`, `frontend/package.json` e `backend-java/docker-compose.yml`.

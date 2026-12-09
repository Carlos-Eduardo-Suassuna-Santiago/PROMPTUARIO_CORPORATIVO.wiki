# Arquitetura

## Visão lógica

```mermaid
flowchart LR
  FE[Frontend React] --> GW[API Gateway<br/>Spring Cloud Gateway]
  GW --> IAM[IAM Service<br/>Spring Boot]
  GW --> PC[Patient-Clinical Service<br/>Spring Boot]
  GW --> AI[AI Service<br/>FastAPI Python]
  GW --> RP[Reporting Service<br/>Spring Boot]

  IAM --> DBI[(PostgreSQL iam_db)]
  PC --> DBP[(PostgreSQL patient_clinical_db)]
  RP --> DBR[(PostgreSQL reporting_db)]
  AI --> DBA[(MongoDB ai_db)]

  GW --> RED[(Redis)]
  IAM --> RED
  AI --> RED
  PC --> MQ[RabbitMQ]
  IAM --> MQ
  AI --> MQ
  RP --> MQ

  PC --> S3[(MinIO/S3)]
  RP --> DBR
  BK[Backup Service] --> DBI
  BK --> DBP
  BK --> DBR
  BK --> DBA
  BK --> S3

  AI --> LLM[Provedor LLM externo]
  IAM --> GOOGLE[Google OAuth]
  IAM --> SMTP[Mailpit/SMTP]

  PROM[Prometheus] -. métricas .-> GW
  PROM -. métricas .-> IAM
  PROM -. métricas .-> PC
  PROM -. métricas .-> AI
  PROM -. métricas .-> RP
  GRAF[Grafana] --> PROM
  OTEL[OpenTelemetry Collector] --> JAEGER[Jaeger]
  GW -. traces .-> OTEL
  IAM -. traces .-> OTEL
  PC -. traces .-> OTEL
  AI -. traces .-> OTEL
```

## Responsabilidade dos componentes

- **Gateway**: termina o acesso externo, aplica segurança reativa, CORS, tracing, blacklist Redis e rate limiting. Comunica-se com serviços por HTTP interno.
- **IAM**: autenticação, identidade e autorização. Publica eventos em RabbitMQ e usa Redis para blacklist e cache/sessões.
- **Patient-Clinical**: bounded context unificado de pacientes e clínica. Contém o worker Spring AMQP interno para PDFs; não há container Celery separado nesse serviço moderno.
- **AI**: recebe eventos clínicos pelo broker, cria jobs no MongoDB e executa chamadas ao LLM. O job assíncrono é iniciado via `asyncio.create_task`.
- **Reporting**: usa PostgreSQL e acesso SQL via `JdbcTemplate`; não depende de Celery na implementação Java atual.
- **Backup**: opera backups PostgreSQL/MongoDB e objetos S3 conforme agendamento ou execução manual.
- **RabbitMQ**: transporte assíncrono de domínio e jobs de workers.
- **Redis**: cache, blacklist e suporte a rate limiting conforme o serviço.
- **MinIO/S3**: documentos de pacientes, receitas, atestados e backups.

## Protocolos

- HTTP/REST entre frontend, Gateway e serviços.
- HMAC-SHA256/JWT entre IAM, Gateway e serviços protegidos.
- AMQP 0-9-1 com RabbitMQ para eventos.
- JDBC sobre PostgreSQL.
- MongoDB Wire Protocol no AI.
- HTTP compatível com API OpenAI no provedor de LLM.
- HTTP para MinIO/S3 e SMTP para email.

Arquivos-fonte: `backend-java/docker-compose.yml`, `backend-java/gateway`, `backend-java/iam-service`, `backend-java/patient-clinical-service`, `backend-java/ai-service`, `backend-java/reporting-service`, `backend-java/backup-service`.

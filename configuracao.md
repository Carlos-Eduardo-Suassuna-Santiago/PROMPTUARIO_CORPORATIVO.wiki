# Configuração e Variáveis de Ambiente

## Nomes principais

| Variável | Serviço | Obrigatória | Padrão conhecido | Uso |
|---|---|---|---|---|
| `JWT_SECRET_KEY` | Gateway/IAM/Patient/AI | Sim em integração | valor somente de desenvolvimento no Compose | Assinar/validar JWT |
| `SERVER_PORT` | Spring/Python | não | `8000` interno | Porta da aplicação |
| `DB_IAM_PASSWORD` | Compose/IAM | não | `iam_pass` | PostgreSQL IAM |
| `DB_CLINICAL_PASSWORD` | Compose/Patient | não | `clinical_pass` | PostgreSQL clínico |
| `DB_REPORTING_PASSWORD` | Compose/Reporting | não | `reporting_pass` | PostgreSQL reporting |
| `DB_AI_PASSWORD` | Compose/AI | não | `ai_pass` | MongoDB AI |
| `RABBITMQ_PASSWORD` | RabbitMQ/IAM/PC/AI | não | `promptuario_pass` | Broker |
| `REDIS_HOST` | Gateway/IAM | não | conforme serviço | Redis |
| `REDIS_PORT` | Gateway/IAM | não | `6379` | Redis |
| `FRONTEND_URL` | Gateway | não | local confirmado no Compose | CORS |
| `FRONTEND_CALLBACK_URL` | IAM | não | URL local | Callback OAuth |
| `GOOGLE_CLIENT_ID` | Compose/IAM | não | `not-configured` | OAuth Google |
| `GOOGLE_CLIENT_SECRET` | Compose/IAM | não | `not-configured` | OAuth Google |
| `OAUTH_REDIRECT_BASE_URL` | Compose/IAM | não | `http://localhost:8000` | Callback OAuth |
| `MINIO_ROOT_USER` | MinIO/PC | não | `promptuario` | Storage |
| `MINIO_ROOT_PASSWORD` | MinIO/PC | não | `promptuario_pass` | Storage |
| `S3_ENDPOINT` | Patient | não | Compose usa MinIO | Endpoint S3 |
| `S3_BUCKET_PATIENT_DOCUMENTS` | Patient | não | `patient-documents` | Bucket |
| `S3_BUCKET_PRESCRIPTIONS` | Patient | não | `prescriptions` | Bucket |
| `LLM_API_KEY` | AI | opcional | vazio | Provedor LLM |
| `LLM_API_BASE_URL` | AI | não | `https://api.openai.com/v1` | API compatível |
| `LLM_MODEL` | AI | não | `gpt-4o-mini` | Modelo |
| `LLM_JSON_MODE` | AI | não | `True` | Saída JSON |
| `MONGODB_URL` | AI | não | composto pelo Compose | MongoDB |
| `RABBITMQ_URL` | AI | não | composto pelo Compose | AMQP |
| `REDIS_URL` | AI | não | composto pelo Compose | Redis DB 2 no Compose |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | aplicações | não | `http://otel-collector:4317` | Telemetria |
| `SERVICE_NAME` | aplicações | não | por serviço | Logs/métricas/traces |
| `LOG_LEVEL` | aplicações | não | `INFO` | Log |

## Banco/serviços

- PostgreSQL por serviço: `iam_db`, `patient_clinical_db`, `reporting_db`;
- MongoDB: `ai_db`;
- Redis: Gateway/IAM usam bancos configuráveis; AI usa DB 2 no Compose moderno;
- MinIO: buckets para documentos, receitas e backups.

## Segredos

Não copie valores reais ou `.env` para a wiki. Em produção, forneça `JWT_SECRET_KEY`, senhas de bancos, credenciais RabbitMQ/MinIO, OAuth e chave LLM por mecanismo seguro de secrets.

## Arquivos

- Compose: `backend-java/docker-compose.yml`;
- Spring: `backend-java/*/src/main/resources/application*.yml`;
- AI: `backend-java/ai-service/app/config.py`;
- exemplo Compose: `backend-java/.env.example` pode existir na instalação real; o Makefile o copia para `.env` se necessário.

Arquivos-fonte: compose, aplicação YAML e módulos de configuração.

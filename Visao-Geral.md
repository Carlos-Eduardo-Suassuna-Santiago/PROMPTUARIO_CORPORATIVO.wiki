# Visão Geral

O PROMPTUARIO é uma plataforma distribuída de prontuário eletrônico para cadastro e gestão de pacientes, consultas, registros clínicos, prescrições, atestados, exames, análises assistidas por IA, relatórios, auditoria e backup. A implementação principal está em `backend-java/`; o serviço de IA continua em Python/FastAPI.

## Módulos principais

| Módulo | Tecnologia | Responsabilidade |
|---|---|---|
| Gateway | Java 21, Spring Cloud Gateway | Entrada única HTTP, roteamento, CORS, JWT, Redis, tracing e rate limiting |
| IAM | Java 21, Spring Boot | Usuários, login, refresh, 2FA, OAuth Google, recuperação de senha e sessões |
| Patient-Clinical | Java 21, Spring Boot | Pacientes, agenda, consultas, prontuários, receitas, exames, atestados e documentos |
| AI | Python 3.12, FastAPI | Análises clínicas assíncronas com LLM, consumidores RabbitMQ e persistência MongoDB |
| Reporting | Java 21, Spring Boot | Relatórios, exportações, agendamento, webhooks e auditoria |
| Backup | Java 21, Spring Boot | Backup e restauração agendados de bancos e objetos |
| Frontend | React, TypeScript, Vite | Interface web para pacientes, médicos, atendentes e administradores |

## Relações entre componentes

- O frontend chama preferencialmente o Gateway em `http://localhost:8000/api/v1`.
- O Gateway encaminha REST para IAM, Patient-Clinical, AI e Reporting.
- IAM, Patient-Clinical e Reporting usam PostgreSQL separados.
- AI usa MongoDB e Redis.
- RabbitMQ distribui eventos entre os serviços.
- Patient-Clinical usa MinIO/S3 para documentos e PDFs.
- Redis é usado pelo Gateway, IAM e AI em funções diferentes.
- Prometheus, Grafana, OpenTelemetry Collector e Jaeger dão suporte operacional.

## Módulos Python identificados

- `backend-java/ai-service`: FastAPI, Uvicorn, Motor, Pydantic, aio-pika, Redis e HTTPX. É o AI ativo no Compose moderno.
- `backend/ai-service`: implementação anterior/auxiliar FastAPI para compatibilidade e scripts.
- `backend/reporting-service`: FastAPI antigo com worker Celery; não é o reporting atual do Compose moderno.
- `backend/patient-clinical-service`: implementação Python anterior; não deve ser confundida com o serviço Java ativo.
- `backend/shared`: bibliotecas compartilhadas Python para JWT, eventos, broker, auditoria e observabilidade.

## Dependências Python relevantes

### AI atual

Fontes: `backend-java/ai-service/requirements.txt`.

- FastAPI e Uvicorn;
- Motor para MongoDB assíncrono;
- Pydantic 2;
- aio-pika para RabbitMQ;
- redis e PyJWT;
- HTTPX e Tenacity;
- OpenTelemetry e prometheus-client;
- Pillow.

### Backend histórico/auxiliar

Os requisitos podem incluir SQLAlchemy assíncrono, Celery, boto3/S3, OpenPyXL, python-jose, passlib/bcrypt, psycopg e Alembic, conforme os módulos em `backend/`.

Arquivos-fonte: `README.md`, `backend-java/README.md`, `backend-java/docker-compose.yml`, diretórios `backend-java/` e `backend/`.

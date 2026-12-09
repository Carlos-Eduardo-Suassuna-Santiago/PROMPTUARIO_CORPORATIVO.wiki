# Docker e Infraestrutura

## Pré-requisitos

- Docker 26 ou superior;
- Docker Compose 2 ou superior;
- GNU Make opcional;
- JDK 21 e Maven para desenvolvimento Java fora do Compose;
- Python 3.12 para o AI fora do Compose;
- Node 20+ para o frontend.

## Compose principal

Arquivo: `backend-java/docker-compose.yml`.

## Bancos e infraestrutura

| Serviço | Imagem | Host | Persistência |
|---|---|---|---|
| `db-iam` | postgres:15-alpine | 5432 interno | `iam_data` |
| `db-patient-clinical` | postgres:15-alpine | 5432 interno | `patient_clinical_data` |
| `db-reporting` | postgres:15-alpine | 5432 interno | `reporting_data` |
| `db-ai` | mongo:7 | 27017 interno | `ai_data` |
| `redis` | redis:7-alpine | 6379 | `redis_data` |
| `rabbitmq` | rabbitmq:3.13-management-alpine | 5672/15672 | `rabbitmq_data` |
| `minio` | mirror dappros/minio | 9000/9001 | `minio_data` |

## Aplicações e portas

| Serviço Compose | Porta host |
|---|---:|
| gateway | 8000 |
| iam-service | 8001 |
| patient-clinical-service | 8002 |
| ai-service | 8004 |
| reporting-service | 8005 |
| backup-service | 8006 |

## Iniciar

```bash
cd backend-java
cp -n .env.example .env 2>/dev/null || true
make up
# equivalente
 docker compose up -d --build
```

Infraestrutura somente:

```bash
make infra-up
```

## Parar, reiniciar e limpar

```bash
make down
make restart
make clean
```

`make clean` executa `docker compose down -v --rmi local`, removendo volumes e imagens locais. Use com cuidado.

## Logs e status

```bash
make ps
make logs
make logs-svc SVC=patient-clinical-service
docker compose ps
docker compose logs -f patient-clinical-service
```

## Migrations

As migrations Flyway são executadas pelo startup dos serviços Spring. Não use `ddl-auto=create/update` para compensar. Verifique logs por erros de schema.

Comandos de psql:

```bash
make db-shell-iam
make db-shell-patient-clinical
make db-shell-reporting
```

## Build

```bash
make build
make build-service SVC=iam-service
 docker compose build --parallel
```

## Health

```bash
make health
curl -f http://localhost:8000/healthz
curl -f http://localhost:8001/healthz
curl -f http://localhost:8002/healthz
curl -f http://localhost:8004/healthz
curl -f http://localhost:8005/healthz
```

Arquivos-fonte: `backend-java/docker-compose.yml`, `backend-java/Makefile` e Dockerfiles.

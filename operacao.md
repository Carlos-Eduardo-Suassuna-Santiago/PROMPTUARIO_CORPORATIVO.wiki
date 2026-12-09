# Operação e Monitoramento

## Inicialização

```bash
cd backend-java
make up
make health
make ps
```

## Parada

```bash
make down
```

## Reiniciar um serviço

```bash
docker compose restart patient-clinical-service
make logs-svc SVC=patient-clinical-service
```

## Reiniciar workers

Os workers PDF são internos ao Patient-Clinical. Reinicie o serviço:

```bash
docker compose restart patient-clinical-service
```

Não inicie um container Celery separado para o Patient-Clinical moderno.

## Backup

```bash
make backup
make backup-once
make status
```

## Restauração

```bash
make restore-db FILE=<arquivo> TARGET=<banco>
make restore-mongo FILE=<arquivo> TARGET=<banco>
```

Antes: isole o ambiente, preserve o estado atual e valide o backup.

## Verificar broker

- Management: `http://localhost:15672`;
- filas: prescription/certificate/DLQ e IAM/clinical;
- health: `docker compose ps rabbitmq`.

## Verificar storage

- Console: `http://localhost:9001`;
- bucket de documentos: `patient-documents`;
- bucket de receitas: `prescriptions`;
- health por container e rede interna.

## Dependências críticas

- PostgreSQL para persistência dos módulos Java;
- MongoDB para AI;
- Redis para IAM/Gateway/AI;
- RabbitMQ para eventos e PDFs;
- MinIO/S3 para objetos;
- JWT secret consistente;
- LLM externo opcional ao startup, mas necessário para análises reais.

Arquivos-fonte: Makefile, Compose, observabilidade e backup.

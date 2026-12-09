# Observabilidade

## Métricas

- Actuator/Prometheus nos serviços Spring;
- Prometheus central em `http://localhost:9090`;
- Grafana em `http://localhost:3001`;
- métricas do AI pelo prometheus-client;
- exportadores PostgreSQL e MongoDB;
- Node Exporter.

## Health checks

- `/healthz` em Gateway, IAM, Patient-Clinical, AI, Reporting e Backup;
- Gateway possui `/healthz/services` agregado;
- containers possuem healthcheck próprio para bancos, Redis, RabbitMQ e MinIO.

## Logs

- `docker compose logs -f --tail=100` mostra todos;
- `make logs-svc SVC=<serviço>` mostra um serviço;
- serviços usam `LOG_LEVEL` configurável;
- eventos estruturados incluem informações como exchange, routing key e eventId onde implementado.

## Tracing

- OpenTelemetry Collector expõe OTLP gRPC `4317` e HTTP `4318`;
- Jaeger UI em `http://localhost:16686`;
- configure `OTEL_EXPORTER_OTLP_ENDPOINT` para o collector;
- o Gateway gera ou preserva `X-Correlation-Id` e `X-Request-Id`.

## Auditoria

- IAM possui `audit_logs` e `user_sessions`;
- Patient-Clinical possui `audit_logs` com correlation/session IDs;
- Reporting possui tabelas de auditoria de relatórios e webhooks;
- ações clínicas registram recurso, entidade, usuário e timestamps onde implementadas.

## Rastrear uma requisição

1. Capture `X-Correlation-Id`/`X-Request-Id` da resposta ou gere no Gateway;
2. procure esse ID nos logs dos serviços;
3. use o trace pelo Jaeger se a instrumentação estiver ativa;
4. para eventos, correlacione por `eventId`, `correlationId` e `eventType`.

Arquivos-fonte: `observabilidade/`, `backend-java/docker-compose.yml` e shared observability.

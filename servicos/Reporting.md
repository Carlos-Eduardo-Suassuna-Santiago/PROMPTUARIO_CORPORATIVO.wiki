# Reporting Service

## Responsabilidade

Relatórios, exportações, agendamento, webhooks e auditoria consolidada.

## Runtime

- Java 21, Spring Boot;
- porta interna `8000`, host `8005`;
- entrada: `reporting-service/src/main/java/br/edu/ifrn/promptuario/reporting/ReportingServiceApplication.java`.

## Persistência

- PostgreSQL `reporting_db`;
- Flyway em `src/main/resources/db/migration`;
- consultas via `JdbcTemplate`;
- pode consultar dados IAM e clínicos por URL JDBC configurada.

## Controllers

- `ReportController` em `/api/v1/reports`;
- `ScheduleController` em `/api/v1/schedules`;
- `WebhookController` em `/api/v1/webhooks`;
- `AuditController` em `/api/v1/audit`;
- `HealthController` em `/healthz`.

## Tabelas

`report_jobs`, `report_schedules`, `daily_stats`, `webhook_configs`, `webhook_delivery_logs`, `report_audit_logs`.

## Executando

```bash
cd backend-java
docker compose up -d db-reporting db-iam db-patient-clinical reporting-service
```

## Variáveis

`DB_REPORTING_*`, URLs/credenciais dos bancos IAM e clínico usados pela auditoria, `JWT_SECRET_KEY`, `REPORTING_WORKER_DELAY_MS`, `SERVICE_NAME` e telemetria.

Pontos de atenção: não confundir com a implementação Python/Celery antiga em `backend/reporting-service`; o Compose moderno usa Spring Boot.

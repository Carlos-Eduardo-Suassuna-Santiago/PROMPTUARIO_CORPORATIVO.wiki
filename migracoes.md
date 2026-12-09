# Migrações

## Flyway

Os serviços Java usam Flyway em `src/main/resources/db/migration`. O Hibernate deve iniciar com `ddl-auto=validate`.

## IAM

- `V1__init_iam_schema.sql`;
- `V2__update_default_admin_password.sql`;
- `V3__init_iam_audit_logs.sql`;
- `V4__add_user_sessions_and_audit_session_id.sql`.

## Patient-Clinical

- `V1__init_patient_clinical_schema.sql`;
- `V2__complete_appointment_when_record_created.sql`;
- `V3__add_audit_session_id.sql`.

O V2 confirma que uma consulta é concluída automaticamente ao criar um prontuário, por trigger ou comportamento correspondente confirmado no SQL.

## Reporting

- `V1__init_reporting_schema.sql`.

## Execução

As migrations são executadas automaticamente pelo startup Spring quando `spring.flyway.enabled=true`.

Com Docker:

```bash
docker compose up -d db-patient-clinical patient-clinical-service
docker compose logs patient-clinical-service
```

Valide:

- migrations aplicadas sem falha;
- Hibernate encontra todas as tabelas/colunas;
- segunda inicialização não reexecuta migrations versionadas;
- `ddl-auto=validate` permanece ativo.

Não use `ddl-auto=create` ou `update` como solução permanente.

Arquivos-fonte: `backend-java/*/src/main/resources/db/migration`.

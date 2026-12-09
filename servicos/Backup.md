# Backup Service

## Responsabilidade

Executar backups e restaurações de PostgreSQL, MongoDB e objetos S3/MinIO. Pode operar por agendamento ou execução única.

## Runtime

- Java 21, Spring Boot;
- porta interna `8000`, host `8006`;
- entrada: `backup-service/src/main/java/br/edu/ifrn/promptuario/backup/BackupServiceApplication.java`.

## Operações confirmadas

- status/health;
- executar backup;
- restaurar banco ou MongoDB;
- manifestos e relatórios de execução;
- volume local `/var/backups`.

## Dependências

PostgreSQL IAM, Patient-Clinical e Reporting; MongoDB AI; MinIO/S3.

## Executando

```bash
cd backend-java
make backup
make backup-once
make status
```

Restauração:

```bash
make restore-db FILE=<arquivo> TARGET=<database>
make restore-mongo FILE=<arquivo> TARGET=<database>
```

Pontos de atenção: restauração é destrutiva operacionalmente; teste em cópia ambiente antes de produção; preserve o `.env` e as credenciais; valide backups e status antes da recuperação.

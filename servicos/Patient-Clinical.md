# Patient-Clinical Service

## Responsabilidade

Domínio unificado de pacientes e clínica: pacientes, alergias, vacinas, medicamentos, documentos, agenda, consultas, prontuários, prescrições, exames e atestados.

## Runtime

- Java 21, Spring Boot;
- porta interna `8000`, host `8002`;
- entrada: `patient-clinical-service/src/main/java/br/edu/ifrn/promptuario/PatientClinicalApplication.java`.

## Persistência

- PostgreSQL `patient_clinical_db`;
- Hibernate com `ddl-auto: validate`;
- Flyway em `src/main/resources/db/migration`;
- S3/MinIO para documentos e PDFs.

## Controllers

- `PatientController`;
- `AppointmentController`;
- `DoctorScheduleController`;
- `MedicalRecordController`;
- `DashboardController`;
- `HealthController`.

## Workers internos

- `PrescriptionPdfWorker`;
- `CertificatePdfWorker`.

Ambos são listeners Spring AMQP dentro do mesmo container. Não existe container `patient-clinical-worker` no Compose moderno.

## Filas

- `prescription.pdf.generation` e DLQ;
- `certificate.pdf.generation` e DLQ;
- `patient_clinical.iam_events`;
- `patient_clinical.clinical_events`.

## Executando

```bash
cd backend-java
make dev-patient-clinical
```

Testes:

```bash
cd backend-java
make test-patient-clinical
```

## Variáveis

`DB_*`, `SPRING_DATASOURCE_*`, `RABBITMQ_*`, `JWT_SECRET_KEY`, `S3_ENDPOINT/ACCESS_KEY/SECRET_KEY/Bucket`, `DASHBOARD_TIME_ZONE` e telemetria.

Pontos de atenção: Flyway deve criar o schema antes da validação Hibernate; bucket ausente pode impedir upload; RabbitMQ indisponível afeta eventos e workers; nem todo contrato legado está publicado ainda.

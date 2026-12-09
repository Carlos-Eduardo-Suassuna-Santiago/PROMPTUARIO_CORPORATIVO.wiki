# Modelos e Banco de Dados

## Estratégia de persistência

- IAM: PostgreSQL `iam_db`, JPA/Flyway;
- Patient-Clinical: PostgreSQL `patient_clinical_db`, JPA/Flyway;
- Reporting: PostgreSQL `reporting_db`, Flyway e `JdbcTemplate`;
- AI: MongoDB `ai_db`;
- Redis: dados técnicos de sessão, blacklist e cache;
- RabbitMQ: eventos transitórios e filas de entrega;
- S3/MinIO: objetos clínicos e backups.

## Patient-Clinical

```mermaid
erDiagram
  PATIENT ||--o{ ALLERGY : possui
  PATIENT ||--o{ VACCINE : possui
  PATIENT ||--o{ CONTINUOUS_MEDICATION : possui
  PATIENT ||--o{ MEDICATION_HISTORY : historico
  PATIENT ||--o{ PATIENT_DOCUMENT : documentos
  PATIENT ||--o{ APPOINTMENT : agenda
  DOCTOR_SCHEDULE ||--o{ TIME_SLOT : oferece
  TIME_SLOT o|--o{ APPOINTMENT : reserva
  APPOINTMENT o|--o| MEDICAL_RECORD : gera
  MEDICAL_RECORD ||--o{ PRESCRIPTION : possui
  MEDICAL_RECORD ||--o{ EXAM_REQUEST : solicita
  MEDICAL_RECORD ||--o{ MEDICAL_CERTIFICATE : emite
  MEDICAL_RECORD ||--o{ MEDICAL_RECORD_HISTORY : historico
  PRESCRIPTION ||--o{ PRESCRIPTION_HISTORY : historico
  EXAM_REQUEST ||--o{ EXAM_REQUEST_HISTORY : historico
  MEDICAL_CERTIFICATE ||--o{ MEDICAL_CERTIFICATE_HISTORY : historico
```

Entidades principais:

- `Patient`: dados pessoais, endereço, contato de emergência, observações, ativo/anônimo e timestamps;
- `Allergy`: substância, severidade, reação e notas;
- `Vaccine`: vacinas relacionadas ao paciente;
- `ContinuousMedication`: medicamento, dose, frequência, via, datas, motivo e status;
- `MedicationHistory`: snapshot de mudanças de medicação;
- `PatientDocument`: metadados do arquivo, tipo, tamanho, MIME, hash e chave S3;
- `DoctorSchedule`: médico, especialidade e período disponível;
- `TimeSlot`: data, início, fim e disponibilidade;
- `Appointment`: paciente, médico, horário, tipo, status, cancelamento e timestamps;
- `MedicalRecord`: relacionamento com consulta/paciente/médico, SOAP, diagnóstico em JSON, assinatura e metadados;
- `Prescription`: medicamentos em JSON, instruções, validade, PDF S3, assinatura;
- `ExamRequest`: tipo, urgência, instruções e resultado;
- `MedicalCertificate`: motivo, dias, datas e PDF;
- `AuditLog`: ação, recurso, entidade, usuário, valores técnicos e correlation/session IDs.

Muitos IDs são `VARCHAR(36)` compatíveis com UUID textual. Campos temporais usam `TIMESTAMPTZ` nas migrations existentes; campos JSON são JSONB.

## IAM

```mermaid
erDiagram
  USER ||--o{ REFRESH_TOKEN : possui
  USER ||--o{ PASSWORD_RESET_TOKEN : solicita
  USER ||--o{ OAUTH_ACCOUNT : vincula
  USER ||--o{ USER_SESSION : abre
  REFRESH_TOKEN o|--o| USER_SESSION : pertence
```

Entidades:

- `User`: email, CPF, senha BCrypt, nome, papel, flags de ativação/verificação/2FA e timestamps;
- `RefreshToken`: hash, expiração, revogação e relacionamento opcional com sessão;
- `PasswordResetToken`: hash, expiração e uso;
- `OAuthAccount`: provedor, ID externo e email;
- `UserSession`: período, IP, user-agent, status e motivo;
- `AuditLog`: trilha técnica das operações.

## Reporting

Tabelas Flyway confirmadas: `report_jobs`, `report_schedules`, `daily_stats`, `webhook_configs`, `webhook_delivery_logs` e `report_audit_logs`.

## MongoDB AI

Coleção `analysis_jobs` com índices confirmados em `patient_id`, `record_id`, `status`, `created_at` e índice único esparso em `source_event_id`.

Campos confirmados incluem tipo de análise, paciente, prontuário, contexto, status, resultado, erros, timestamps e vínculo com evento de origem.

## Dados sensíveis

- Dados pessoais e clínicos: pacientes, prontuários, diagnósticos, receitas e atestados;
- Credenciais técnicas: hash de senha, tokens revogados, tokens de reset e segredos OAuth;
- Dados de auditoria: IP, user-agent, correlation/request/session ID e valores antes/depois;
- Dados técnicos: caches, eventos, métricas e logs;

Os arquivos e URLs secretas não devem ser publicados na wiki. Os volumes Docker preservam os dados localmente.

Arquivos-fonte: migrations em `backend-java/*/src/main/resources/db/migration`, entidades JPA e serviços AI.

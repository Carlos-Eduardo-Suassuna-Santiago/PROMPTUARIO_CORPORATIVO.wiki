# APIs e Endpoints

Todas as APIs públicas passam pelo Gateway em `/api/v1`. Os serviços também podem ser acessados diretamente em ambiente local pelas portas host documentadas.

## Convenções

- JSON usa `snake_case` nos contratos atuais conciliados pelo backend.
- Endpoints protegidos esperam `Authorization: Bearer <token>`.
- Papéis: `ADMIN`, `DOCTOR`, `ATTENDANT`, `PATIENT`.
- Padrões HTTP: `GET`, `POST`, `PATCH`, `DELETE`.
- Datas são indicadas como `yyyy-MM-dd`; timestamps seguem o padrão do sistema conforme DTO/entidade.

## IAM

| Método | Caminho | Responsabilidade | Acesso |
|---|---|---|---|
| POST | `/api/v1/auth/login` | Login por email/senha | público |
| POST | `/api/v1/auth/refresh` | Renovar token | público |
| POST | `/api/v1/auth/logout` | Revogar refresh/logout | autenticação |
| POST | `/api/v1/auth/change-password` | Alterar senha autenticada | autenticado |
| POST | `/api/v1/auth/forgot-password` | Solicitar recuperação | público |
| POST | `/api/v1/auth/reset-password` | Redefinir senha | público |
| POST | `/api/v1/auth/register-patient` | Autocadastro de paciente | público |
| GET | `/api/v1/auth/oauth/google` | Iniciar OAuth Google | público |
| GET | `/api/v1/auth/oauth/google/callback` | Callback OAuth | público |
| GET | `/api/v1/users/me` | Perfil do usuário autenticado | autenticado |
| GET | `/api/v1/users/doctors` | Listar médicos | confirmação de autorização no gateway |
| GET | `/api/v1/users/` | Listar usuários com filtro/paginação | ADMIN |
| POST | `/api/v1/users/` | Criar usuário | ADMIN ou ATTENDANT, com restrições |

## Patient-Clinical

| Método | Caminho | Responsabilidade | Acesso |
|---|---|---|---|
| GET | `/api/v1/patients` | Pesquisa paginada | ADMIN/DOCTOR/ATTENDANT |
| POST | `/api/v1/patients` | Criar paciente | ADMIN/ATTENDANT |
| GET | `/api/v1/patients/me` | Dados do paciente atual | PATIENT |
| GET/PATCH/DELETE | `/api/v1/patients/{id}` | Consultar, atualizar ou anonimizar | conforme papel e propriedade |
| POST/GET | `/api/v1/patients/{id}/allergies` | Cadastrar/listar alergias | ADMIN/DOCTOR/ATTENDANT/PATIENT |
| POST/GET | `/api/v1/patients/{id}/vaccines` | Cadastrar/listar vacinas | conforme papel |
| POST/GET | `/api/v1/patients/{id}/medications` | Cadastrar/listar medicamentos | conforme papel |
| POST | `/api/v1/patients/{id}/documents/upload` | Upload multipart | ADMIN/DOCTOR/ATTENDANT |
| GET | `/api/v1/patients/{id}/documents` | Listar documentos | conforme papel |
| GET | `/api/v1/patients/{id}/summary` | Resumo clínico | conforme papel |
| GET/POST | `/api/v1/appointments` | Listar/criar consultas | conforme papel |
| GET | `/api/v1/appointments/{id}` | Consultar consulta | autenticado |
| PATCH | `/api/v1/appointments/{id}/confirm` | Confirmar consulta | ADMIN/DOCTOR |
| PATCH | `/api/v1/appointments/{id}/cancel` | Cancelar consulta | conforme controller |
| PATCH | `/api/v1/appointments/{id}/complete` | Concluir consulta | ADMIN/DOCTOR |
| POST/GET | `/api/v1/schedules` | Criar/listar agendas | ADMIN/DOCTOR/ATTENDANT |
| GET | `/api/v1/schedules/{id}/available-slots` | Consultar horários disponíveis | público no controller |
| POST/GET/PATCH | `/api/v1/records` | Criar, listar e obter prontuários | DOCTOR/ADMIN para escrita |
| GET | `/api/v1/records/patient/{patientId}` | Histórico paginado do paciente | autenticado |
| POST/GET | `/api/v1/records/{recordId}/prescriptions` | Prescrição | médico/admin para escrita |
| GET | `/api/v1/records/{recordId}/prescriptions/{prescriptionId}/pdf` | PDF da prescrição | autenticado |
| POST/PATCH | `/api/v1/records/{recordId}/exams` | Criar e atualizar resultados | conforme papel |
| POST/GET PDF | `/api/v1/records/{recordId}/certificates` | Criar/listar atestado e obter PDF | conforme papel |

## AI

| Método | Caminho | Responsabilidade | Autenticação |
|---|---|---|---|
| POST | `/api/v1/ai/analyze` | Criar job de análise | DOCTOR/ADMIN |
| GET | `/api/v1/ai/jobs/{job_id}` | Consultar job | DOCTOR/ADMIN |
| GET | `/api/v1/ai/records/{record_id}/analyses` | Listar análises do prontuário | DOCTOR/ADMIN |
| GET | `/api/v1/ai/debug/errors` | Últimos 5 jobs falhos | sem dependência explícita |

Corpo mínimo de `/ai/analyze`:

```json
{
  "analysis_type": "SYMPTOM_ANALYSIS",
  "patient_id": "<id>",
  "record_id": "<id-opcional>",
  "context": {}
}
```

Resposta de criação: HTTP `202` com `job_id` e `status: PENDING`.

## Reporting

Os controladores confirmados usam `/api/v1/reports`, `/api/v1/schedules`, `/api/v1/webhooks` e `/api/v1/audit`. Os detalhes finais de cada método devem ser confirmados na implementação antes de gerar SDK externo.

## Health

- Gateway: `GET /healthz` e `GET /healthz/services`;
- IAM: `GET /healthz`;
- Patient-Clinical: `GET /healthz`;
- AI: `GET /healthz`;
- Reporting: `GET /healthz`;
- Backup: `GET /healthz`.

Arquivos-fonte: controllers em `backend-java/*/src/main/java` e `backend-java/ai-service/app/main.py`.

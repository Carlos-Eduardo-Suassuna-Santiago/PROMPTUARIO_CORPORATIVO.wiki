# Eventos e Mensageria

## Infraestrutura

RabbitMQ 3.13 usa porta AMQP `5672` e Management em `15672`.

## Exchanges confirmadas

- `domain.events`: eventos clínicos e jobs de domínio;
- `iam.events`: eventos de usuários;
- Troca legado/híbrida Python `promptuario.clinical` usada pela implementação anterior;
- Exchanges antigas `promptuario.iam`, `promptuario.patient`, `promptuario.ai` em `backend/shared`.

## Rotas Java modernas

| Exchange | Routing key | Destino |
|---|---|---|
| `iam.events` | `user.created` | `patient_clinical.iam_events` |
| `iam.events` | `user.deactivated` | `patient_clinical.iam_events` |
| `domain.events` | `medical_record.created` | `patient_clinical.clinical_events` |
| `domain.events` | `prescription.generated` | `patient_clinical.clinical_events` |
| `domain.events` | `prescription.pdf.generate` | `prescription.pdf.generation` |
| `domain.events` | `certificate.pdf.generate` | `certificate.pdf.generation` |

## Payloads principais

O AI aceita campos novos em camelCase e antigos em snake_case:

- `eventId` ou `event_id`;
- `eventType` ou `event_type`;
- `recordId` ou `record_id`;
- `prescriptionId` ou `prescription_id`;
- `patientId` ou `patient_id`;
- `correlationId` ou `correlation_id`.

O consumidor usa `source_event_id` no MongoDB com índice único esparso para deduplicar análises automáticas.

## Fluxo clínico assíncrono

```mermaid
sequenceDiagram
  participant PC as Patient-Clinical
  participant MQ as RabbitMQ
  participant AI as AI Python
  participant DB as MongoDB
  participant LLM as Provedor LLM

  PC->>MQ: publish medical_record.created
  MQ->>AI: entregar evento
  AI->>DB: criar job único por eventId
  AI->>LLM: analisar sintomas
  AI->>DB: atualizar resultado
  AI-->>MQ: publicar AnalysisCompletedEvent se aplicável
```

## PDF

- `PrescriptionPdfWorker` e `CertificatePdfWorker` são listeners Spring internos do Patient-Clinical;
- concorrência inicial confirmada: 2 consumidores, até 6;
- retentativas: 3;
- filas possuem DLQ;
- falha sem requeue quando esgotadas as tentativas;
- PDF é armazenado no bucket conforme a implementação.

## Celery

- Não existe worker Celery separado no Patient-Clinical moderno.
- Não existe worker Celery no AI moderno.
- `backend/reporting-service` possui implementação Python/Celery histórica/auxiliar com Redis como broker/backend.
- O reporting moderno é Spring Boot e não deve ser executado com o worker antigo.

## Compatibilidade

Existe divergência de contratos entre `backend/shared/events` antigo e o Java moderno. A auditoria do repositório registra como pendência a publicação dupla nos contratos legado e novo. Não considere os dois namespaces equivalentes sem teste de integração.

Arquivos-fonte: configurações RabbitMQ dos serviços Java e `backend/shared/events`.

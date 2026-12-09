# Fluxos Principais

## Inicialização

```mermaid
sequenceDiagram
  participant C as Compose
  participant DB as Bancos
  participant MQ as RabbitMQ
  participant S as Serviços
  participant GW as Gateway

  C->>DB: iniciar PostgreSQL/Mongo
  C->>MQ: iniciar broker
  C->>S: iniciar serviços após dependências saudáveis
  S->>DB: Flyway/JPA validate
  S->>MQ: declarar exchange/filas/bindings
  C->>GW: iniciar Gateway por último
```

## Login

```mermaid
sequenceDiagram
  participant U as Usuário
  participant GW as Gateway
  participant IAM as IAM
  participant R as Redis

  U->>GW: POST /auth/login
  GW->>IAM: encaminhar credenciais
  IAM->>IAM: validar BCrypt/2FA
  IAM-->>GW: access e refresh token
  GW-->>U: retorno de tokens
  U->>GW: Authorization Bearer
  GW->>R: consultar blacklist
  GW->>IAM: rotas protegidas conforme papel
```

## Cadastro clínico

1. paciente é criado ou identificado;
2. consulta é agendada em horário disponível;
3. consulta é confirmada pelo atendente/médico;
4. médico cria prontuário SOAP;
5. prontuário gera evento `medical_record.created`;
6. AI cria análise assíncrona de sintomas;
7. prescrição pode ser criada;
8. evento `prescription.generated` dispara análise e/ou job PDF.

## Upload de documento

```mermaid
sequenceDiagram
  participant C as Cliente
  participant PC as Patient-Clinical
  participant S3 as MinIO/S3
  participant DB as PostgreSQL

  C->>PC: multipart upload
  PC->>S3: armazenar objeto
  S3-->>PC: chave ou localização
  PC->>DB: persistir metadados
  PC-->>C: document response
```

## PDF de prescrição/atestado

```mermaid
sequenceDiagram
  participant PC as Patient-Clinical
  participant MQ as RabbitMQ
  participant W as Spring AMQP Worker
  participant S3 as MinIO/S3

  PC->>MQ: publicar job PDF
  MQ->>W: entregar mensagem
  W->>PC: carregar dados/paciente
  W->>W: renderizar PDF
  W->>S3: enviar PDF
  W->>PC: atualizar chave/data
  W-->>MQ: ACK
```

## Relatórios

- Report Controller recebe solicitação ou exportação;
- `ReportJob` é persistido conforme implementação;
- Schedule configura execução recorrente;
- Webhooks registram delivery e podem receber notificações;
- Audit registra operações técnicas.

## Backup

- Backup Service inicia por agendamento ou comando;
- executa dump PostgreSQL/MongoDB e sincronização S3 quando habilitado;
- grava manifest/status;
- restauração exige target e arquivo aprovado localmente.

Arquivos-fonte: controllers/services/workers Java e AI.

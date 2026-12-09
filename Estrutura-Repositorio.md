# Estrutura do Repositório

```text
PROMPTUARIO_CORPORATIVO/
├── backend-java/                 # implementação principal
│   ├── gateway/                  # entrada HTTP reativa
│   ├── iam-service/              # identidade e autorização
│   ├── patient-clinical-service/ # paciente e domínio clínico
│   ├── ai-service/               # FastAPI/Python ativo
│   ├── reporting-service/        # relatórios Java
│   └── backup-service/           # backup/restauração Java
├── backend/                      # implementação anterior/compatibilidade Python
├── frontend/                     # React/TypeScript
├── tests/                        # suítes, runners e Newman
├── ci/                           # smoke runner
├── observabilidade/              # configuração monitoramento
└── DOCUMENTATION/                # documentação histórica e diagramas
```

## Estrutura típica Java

```text
servico/
├── pom.xml
├── Dockerfile
├── src/main/java/br/edu/ifrn/promptuario/
│   ├── *Application.java       # entrada Spring Boot
│   ├── config/                 # AMQP, segurança, storage, propriedades
│   ├── controller/ ou web/     # endpoints REST
│   ├── domain/                 # entidades, schemas/DTOs e serviços
│   ├── infrastructure/         # repositórios, eventos e integrações
│   └── modules/                # módulos de domínio no patient-clinical
└── src/main/resources/
    ├── application.yml
    └── db/migration/           # scripts Flyway
```

## Patient-Clinical

- API/controllers: `modules/patient/controller`, `modules/clinical/controller`;
- DTOs: `modules/patient/dto`, `modules/clinical/dto`;
- entidades: `modules/patient/entity`, `modules/clinical/entity`;
- repositórios: `modules/patient/repository`, `modules/clinical/repository`;
- workers: `modules/clinical/worker` e classes `*PdfWorker`;
- jobs RabbitMQ: classes em `infrastructure/events` ou `modules/clinical/service`;
- configurações: `src/main/resources/application*.yml`;
- migrations: `src/main/resources/db/migration`;
- testes: `src/test/java`.

## AI Python

```text
backend-java/ai-service/
├── app/main.py
├── app/config.py
├── app/domain/schemas.py
├── app/domain/services/
├── app/infrastructure/
├── tests/
├── requirements.txt
└── Dockerfile
```

- entrada e routers: `app/main.py`;
- schemas Pydantic: `app/domain/schemas.py`;
- regra de processamento: `app/domain/services/`;
- LLM, Mongo e outras integrações: `app/infrastructure/`;
- configurações: `app/config.py`;
- arquivos compartilhados Python: `backend/shared/`.

Arquivos-fonte: árvore real dos diretórios `backend-java/`, `backend/`, `frontend/` e `tests/`.

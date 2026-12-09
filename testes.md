# Testes

## Frameworks

- Java: JUnit 5, Spring Boot Test, Mockito, AssertJ;
- Java containerizado: Testcontainers;
- Python: pytest, pytest-asyncio, pytest-cov;
- Frontend: Vitest;
- E2E/API: Newman/Postman;
- Smoke e carga: scripts PowerShell/Python/JS.

## Comandos Java

```bash
cd backend-java/iam-service && mvn clean test
cd backend-java/patient-clinical-service && mvn clean test
cd backend-java/gateway && mvn clean test
cd backend-java/reporting-service && mvn clean test
cd backend-java/backup-service && mvn clean test
```

## Comandos pelo Makefile

```bash
cd backend-java
make test
make test-svc SVC=iam-service
make test-patient-clinical
make test-ai
```

## Python

```bash
cd backend-java/ai-service
JWT_SECRET_KEY=<chave-teste> PYTHONPATH=.. \
python -m pytest tests/ -m 'not integration' -o asyncio_mode=auto -v
```

O diretório central `tests/python` cobre AI, reporting e shared:

```bash
cd backend-java
PYTHONPATH=. python -m pytest ../tests/python
```

No backend antigo, `pytest.ini` aponta para `../tests/python`.

## Frontend

```bash
cd frontend
npm run test
npm run build
npm run lint
npm run type-check
```

## Testcontainers

IAM e Patient-Clinical possuem dependências Testcontainers para PostgreSQL e RabbitMQ; Patient-Clinical também usa estruturas LocalStack/MinIO no teste existente. Docker ativo é necessário para integração real.

Sem Docker, testes com Testcontainers devem ser pulados ou anunciados como indisponíveis, conforme a implementação.

## Fixtures relevantes

- `tests/python/conftest.py` fornece ambiente Python compartilhado;
- mocks do LLM, Redis, Mongo e RabbitMQ dependem dos testes específicos;
- smoke scripts usam credenciais administrativas locais para verificar login e health.

## Categorias documentadas

- unitários;
- integração Java;
- contrato;
- segurança;
- smoke;
- E2E;
- carga;
- mutação;
- Newman/Postman.

Arquivos-fonte: `tests/README*.md`, `backend-java/ai-service/pytest.ini`, POMs Java e diretórios de testes.

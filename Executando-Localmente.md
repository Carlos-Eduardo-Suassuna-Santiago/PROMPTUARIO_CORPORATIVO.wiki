# Executando Localmente

## Caminho recomendado: Docker Compose

1. Entre em `backend-java`.
2. Opcionalmente crie `.env` a partir de `.env.example`.
3. Execute `make up` ou `docker compose up -d --build`.
4. Aguarde os healthchecks.
5. Execute `make health`.

Acesso:

- Gateway: `http://localhost:8000`;
- IAM: `http://localhost:8001`;
- Patient-Clinical: `http://localhost:8002`;
- AI docs: `http://localhost:8004/docs`;
- Reporting: `http://localhost:8005`;
- RabbitMQ: `http://localhost:15672`;
- MinIO: `http://localhost:9001`.

## Desenvolvimento de um serviço Java

```bash
cd backend-java/iam-service
mvn spring-boot:run
```

O mesmo padrão funciona para Patient-Clinical e Gateway, desde que o ambiente tenha o JDK 21 e dependências de banco/broker disponíveis.

## Desenvolvimento do AI

Com Compose:

```bash
cd backend-java
make dev-ai
```

Localmente:

```bash
cd backend-java/ai-service
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
JWT_SECRET_KEY=<chave-local> PYTHONPATH=.. uvicorn app.main:app --reload --port 8004
```

## Frontend

```bash
cd frontend
npm ci
npm run dev
```

O frontend deve apontar para `http://localhost:8000/api/v1` por configuração Vite/ambiente.

## Teste rápido de login

```bash
curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@promptuario.health","password":"<senha-local>"}'
```

Não registre credenciais reais neste documento.

## Encerramento

```bash
cd backend-java
make down
```

Para apagar dados locais:

```bash
make clean
```

Arquivos-fonte: README principal, `backend-java/README.md`, Makefile e scripts.

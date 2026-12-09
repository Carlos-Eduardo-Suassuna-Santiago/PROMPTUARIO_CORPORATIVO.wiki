# AI Service

## Responsabilidade

Executar análises clínicas com um provedor compatível com OpenAI: interações medicamentosas, análise de sintomas e resumo clínico. Consome eventos RabbitMQ e persiste jobs no MongoDB.

## Runtime

- Python 3.12, FastAPI e Uvicorn;
- porta interna `8000`, host `8004`;
- entrada: `backend-java/ai-service/app/main.py`;
- Dockerfile: `backend-java/ai-service/Dockerfile`.

## Endpoints

- `POST /api/v1/ai/analyze` — cria job assíncrono;
- `GET /api/v1/ai/jobs/{job_id}`;
- `GET /api/v1/ai/records/{record_id}/analyses`;
- `GET /api/v1/ai/debug/errors`;
- `GET /healthz`.

## Processamento

- jobs em MongoDB `analysis_jobs`;
- cache Redis;
- aio-pika para publicar/consumir RabbitMQ;
- `asyncio.create_task` para execução assíncrona;
- retry e circuit breaker no cliente LLM;
- deduplicação por `source_event_id` no MongoDB.

## Dependências principais

FastAPI, Uvicorn, Motor, Pydantic, redis, PyJWT, aio-pika, HTTPX, Tenacity, Pillow, OpenTelemetry e prometheus-client.

## Executando

```bash
cd backend-java
make dev-ai
```

Testes:

```bash
cd backend-java
make test-ai
```

## Variáveis

`MONGODB_URL`, `RABBITMQ_URL`, `REDIS_URL`, `JWT_SECRET_KEY`, `JWT_ALGORITHM`, `LLM_API_KEY`, `LLM_API_BASE_URL`, `LLM_MODEL`, `LLM_JSON_MODE`, timeout, retry, cache e telemetria.

Pontos de atenção: a chave LLM é opcional no startup, mas análise real exige credenciais; o `/debug/errors` não possui autenticação explícita no código e deve ser tratado como administrativo; resultados são apoio clínico e não substituem decisão médica.

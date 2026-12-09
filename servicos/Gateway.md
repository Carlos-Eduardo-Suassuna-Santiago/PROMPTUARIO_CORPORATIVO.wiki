# Gateway

## Responsabilidade

Entrada única do sistema. Roteia `/api/v1/**` e recursos auxiliares para os microsserviços, aplica CORS, valida JWT, verifica blacklist Redis, aplica rate limiting e propaga correlation/request IDs.

## Runtime

- Java 21, Spring Boot, Spring Cloud Gateway, WebFlux/Netty;
- porta interna `8000`, host `8000`;
- entrada: `gateway/src/main/java/br/edu/ifrn/promptuario/gateway/GatewayApplication.java`.

## Rotas

- IAM: `/api/v1/auth/**`, `/api/v1/users/**`;
- Patient-Clinical: `/api/v1/patients/**`, `/appointments/**`, `/schedules/**`, `/records/**`, `/dashboard/**`;
- AI: `/api/v1/ai/**`;
- Reporting: `/api/v1/reports/**`, `/admin/**`, `/audit/**`;
- RabbitMQ Management: `/rabbitmq/**`;
- métricas: `/metrics`;
- saúde: `/healthz`, `/healthz/services`.

## Integrações

- Redis para blacklist e rate limiting;
- JWT compartilhado com os serviços;
- rotas downstream configuradas por URL;
- RabbitMQ Management via proxy.

## Executando

```bash
cd backend-java
make dev-ai # se quiser só subir o AI
# ou stack completa
docker compose up -d gateway
```

## Build

```bash
cd backend-java/gateway
./mvnw clean test
# ou pela raiz
cd backend-java
docker compose build gateway
```

## Variáveis

`REDIS_HOST`, `REDIS_PORT`, `FRONTEND_URL`, `JWT_SECRET_KEY`, `GATEWAY_LOG_LEVEL`, URLs dos serviços e `RABBITMQ_MANAGEMENT_URL`.

Pontos de atenção: manutenção da mesma chave JWT, propagação de headers de identidade e compatibilidade de paths no frontend.

Arquivo-fonte: `gateway/src/main/resources/application.yml` e classes `config/filter/handler`.

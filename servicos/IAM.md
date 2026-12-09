# IAM Service

## Responsabilidade

Autenticação, usuários, papéis, OAuth Google, 2FA TOTP, sessões, recuperação de senha, blacklist de tokens e publicação de eventos IAM.

## Runtime

- Java 21, Spring Boot;
- porta interna `8000`, host `8001`;
- entrada: `iam-service/src/main/java/br/edu/ifrn/promptuario/iam/IamServiceApplication.java`.

## Persistência e cache

- PostgreSQL `iam_db`;
- Redis para blacklist de tokens e suporte a segurança;
- RabbitMQ exchange `iam.events`;
- Flyway em `src/main/resources/db/migration`.

## Controllers principais

- `AuthController`: login, refresh, logout, senha, recuperação e cadastro;
- `OAuthController`: Google OAuth e vínculo de contas;
- `UserController`: usuários, médicos, papéis e desativação;
- `HealthController`: `/healthz`.

## Eventos

Publica eventos em `iam.events`, incluindo `user.created` e `user.deactivated`.

## Executando

```bash
cd backend-java
 docker compose up -d db-iam redis rabbitmq iam-service
```

Testes:

```bash
cd backend-java/iam-service
mvn clean test
```

## Variáveis

`DB_IAM_HOST/USER/PASS`, `REDIS_HOST/PORT/DATABASE`, `RABBITMQ_*`, `JWT_SECRET_KEY`, `IAM_RABBITMQ_EXCHANGE`, `GOOGLE_OAUTH_CLIENT_ID/SECRET/REDIRECT_URI`, `FRONTEND_CALLBACK_URL`.

Pontos de atenção: manter JWT consistente com Gateway/AI/Patient-Clinical; não expor credenciais; OAuth real exige registro externo; Mail/recuperação depende da configuração disponível.

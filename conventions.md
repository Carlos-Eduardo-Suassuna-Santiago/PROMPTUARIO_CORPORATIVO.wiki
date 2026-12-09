# Convenções de Desenvolvimento

## Organização

- arquitetura híbrida Java 21 + AI Python 3.12;
- cada microsserviço possui seu próprio banco ou persistência;
- frontend acessa o sistema pelo Gateway;
- novos contratos devem ser registrados em DTO/Pydantic e testados;
- migrations são versionadas por Flyway.

## Java

- Spring Boot na classe `*Application`;
- controllers separados por domínio;
- DTO Java Records ou classes imutáveis para payload;
- JPA para Patient/IAM; `JdbcTemplate` em Reporting;
- `@PreAuthorize` ou validação explícita para proteção;
- testes JUnit 5 e Spring Boot Test.

## Python

- FastAPI para APIs;
- Pydantic para contratos;
- configuração por settings;
- async Motor/Redis/aio-pika no AI;
- pytest para testes;
- `asyncio_mode=auto` nos comandos documentados.

## JSON

- o frontend/Java atual utiliza `snake_case` em vários contratos;
- aliases camelCase/snake_case são aceitos em eventos AI;
- nomes públicos não devem ser alterados sem atualização de frontend, Swagger e testes.

## RabbitMQ

- exchanges duráveis;
- filas duráveis quando entrega deve sobreviver a reinício;
- DLQ para workers críticos;
- payload com `eventId`, `timestamp`, `correlationId` e tipo quando implementado;
- consumos devem ser idempotentes por eventId.

## Docker

- não subir worker separado para Patient-Clinical;
- usar redes internas;
- publicar somente portas necessárias;
- usar volumes para dados persistentes;
- não executar `down -v` em dados que precisam ser preservados.

Arquivos-fonte: convenções documentadas no código, DTOs, controllers e Compose.

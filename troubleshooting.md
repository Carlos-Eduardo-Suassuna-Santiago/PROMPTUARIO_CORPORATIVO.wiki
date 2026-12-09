# Troubleshooting

## Container não inicia

**Diagnóstico:** `docker compose ps`; `docker compose logs <serviço>`.
**Solução:** aguarde healthcheck das dependências, confira `.env`, rebuild com `docker compose up -d --build`.

## Banco inacessível

**Diagnóstico:** `docker compose exec db-iam pg_isready -U iam -d iam_db` ou equivalente.
**Solução:** suba DB antes do serviço, confira senha/host interno e volume corrompido se persistir.

## Migration falhando

**Diagnóstico:** logs da aplicação contendo Flyway ou Hibernate.
**Solução:** confirme que o banco está limpo ou que migrations anteriores foram aplicadas; não use `ddl-auto=create/update` para esconder incompatibilidade; revise checksum, esquema e permissões.

## RabbitMQ indisponível

**Diagnóstico:** health do container e painel `15672`.
**Solução:** confirme usuário/senha, rede `backend`, conexão AMQP e restart do serviço; inspeccione filas/DLQ.

## Eventos não chegam ao AI

**Diagnóstico:** confirme exchange, routing key e binding no RabbitMQ.
**Solução:** verifique compatibilidade novo/legado, payload com IDs obrigatórios, logs do consumer e índice `source_event_id` no MongoDB.

## PDF não gerado

**Diagnóstico:** logs do Patient-Clinical, fila `prescription.pdf.generation` ou `certificate.pdf.generation`, status do MinIO.
**Solução:** confira bucket, chave S3, dados da prescrição/atestado, concorrência e mensagens na DLQ.

## Upload falhando

**Diagnóstico:** status HTTP, logs S3 e existência do bucket.
**Solução:** confirme endpoint MinIO, access/secret, bucket e permissões; teste o endpoint de saúde `http://minio:9000/minio/health/live` dentro da rede.

## Auth ou 401

**Diagnóstico:** expirou token, chave JWT divergente ou token revogado.
**Solução:** faça login/refresh, confira `JWT_SECRET_KEY` nos módulos, Redis de blacklist e clocks dos containers.

## 403 por papel

**Diagnóstico:** token não contém papel esperado ou controller exige propriedade.
**Solução:** confira claim `role`, usuário ativo e contexto do recurso solicitado.

## Email não enviado

**Diagnóstico:** logs IAM e configuração SMTP/Mailpit.
**Solução:** em local use Mailpit na porta 8025/1025; em externo confirme credenciais e remetente.

## AI sem resposta do LLM

**Diagnóstico:** `GET /healthz` e logs LLM/circuit breaker.
**Solução:** confirme `LLM_API_KEY`, base URL, modelo, timeout e chave compatível com API externa.

## Porta ocupada

**Diagnóstico:** `ss -ltnp | grep <porta>`.
**Solução:** pare processo ou altere o mapeamento de porta no Compose sem conflitar com documentação.

## Permissões de arquivos

**Diagnóstico:** logs Docker/backup e `ls -la` no diretório montado.
**Solução:** ajuste proprietário/permissão no host e o volume para evitar execução como root desnecessária.

## Limpeza destrutiva

Não execute `make clean` ou `docker compose down -v` em ambiente que contenha dados que não possam ser reconstruídos.

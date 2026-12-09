# Pontos Não Confirmados no Código

Esta página registra itens cuja auditoria não encontrou evidência suficiente ou que dependem de ambiente externo.

- Contrato RabbitMQ legado/novo ainda não confirmado como publicação dupla definitiva em todos os produtores Java.
- Publicação de eventos Python antigos pode usar exchange `promptuario.clinical`, enquanto o Java usa `domain.events`.
- Detalhes finais de todos os endpoints Reporting não foram normalizados em uma especificação OpenAPI única.
- Limites exatos de MIME/tamanho de upload dependem do controller/DTO e devem ser confirmados em teste.
- Configuração real de SMTP/IMail em produção não está documentada no Compose; Mailpit é o ambiente local confirmado.
- Estado de deployment do backend antigo em `backend/`; o Compose moderno é `backend-java/docker-compose.yml`.
- Credenciais OAuth Google reais não foram fornecidas nem devem ser registradas.
- Chaves e endpoints do provedor LLM dependem de configuração externa.
- Volumes `prometheus_data` e `grafana_data` são referenciados no Compose sem declaração final visível em uma leitura parcial; validar a seção `volumes` completa antes de operação persistente.
- Integração real com Docker/MinIO/RabbitMQ não pode ser considerada aprovada sem executar o ambiente no host atual.
- Visualização real de PDF depende de dados clínicos completos e execução dos workers.
- A auditoria Mongo do AI foi identificada como desabilitada no código atual.
- Comportamentos antigos Celery permanecem somente no backend histórico e não devem ser assumidos como ativos no stack moderno.

## Informações sensíveis não publicadas

Não foram reproduzidas nesta wiki:

- JWT secretos reais;
- senhas de bancos;
- credenciais RabbitMQ/Redis/MinIO;
- credenciais Google OAuth;
- chave da API LLM;
- tokens de usuário;
- dados pessoais ou clínicos;
- manifests ou backups reais.

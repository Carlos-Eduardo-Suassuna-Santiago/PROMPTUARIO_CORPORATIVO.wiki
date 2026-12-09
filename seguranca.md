# Segurança

## Práticas observadas

- JWT HS256 compartilhado entre IAM, Gateway e serviços;
- senhas BCrypt;
- hash para refresh/reset tokens;
- Resource Server no IAM e paciente;
- controle por roles `ADMIN`, `DOCTOR`, `ATTENDANT`, `PATIENT`;
- validação dos DTOs com Jakarta Validation;
- blacklist Redis no Gateway/IAM;
- CORS configurável no Gateway;
- CSRF desabilitado em contexto de API stateless;
- correlation/request IDs para rastreio;
- audit logs com session/correlation IDs;
- uploads com metadados, tamanho, MIME e hash; armazenamento S3/MinIO;
- backups com status e requisitos de credenciais separadas.

## Dados sensíveis

São dados sensíveis: identificação pessoal, CPF, endereço, contatos de emergência, prontuários, diagnósticos, receitas, atestados, resultados clínicos, hashes de credenciais e IPs/sessões.

## Upload

- paciente/documentos usa multipart no Patient-Clinical;
- metadados são persistidos no banco;
- objeto é armazenado no S3/MinIO;
- a validação de tipo/tamanho exata deve ser confirmada nos DTOs/controllers antes de configuração pública.

## Recomendações

Estas são melhorias possíveis, não afirmações de implementação:

- trocar todos os segredos padrão antes de compartilhamento ou produção;
- restringir `/debug/errors` no AI por papel;
- validar vínculos de paciente em todas as rotas de consulta;
- automatizar testes de contrato camelCase/snake_case e RabbitMQ;
- evitar publicação dupla até confirmação dos consumidores;
- manter migrations e `ddl-auto=validate` em ambientes reais;
- proteger interfaces administrativas RabbitMQ/MinIO/Grafana por rede ou autenticação forte.

Arquivos-fonte: security configs Java, DTOs, compose e controllers.

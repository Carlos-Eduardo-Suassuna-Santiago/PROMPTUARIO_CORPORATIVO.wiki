# Autenticação e Autorização

## Login

1. O cliente envia credenciais para `POST /api/v1/auth/login`.
2. O IAM valida email e senha usando BCrypt.
3. Se 2FA estiver habilitado, o código TOTP é validado.
4. O IAM gera access token JWT e refresh token.
5. O cliente envia o access token em `Authorization: Bearer <token>` ao Gateway.

## JWT

- Algoritmo confirmado: HS256/HMAC-SHA256.
- Claims compartilhados incluem `sub`, `role`, `email`, `type`, `iat`, `exp` e `jti` para refresh.
- O `JWT_SECRET_KEY` deve ser igual nos serviços participantes.
- O Gateway propaga headers de identidade: `X-User-Id`, `X-User-Role`, `X-User-Email`.
- O Gateway pode bloquear um token presente na blacklist Redis.

## Papéis

- `ADMIN`;
- `DOCTOR`;
- `ATTENDANT`;
- `PATIENT`.

A autorização aparece em `@PreAuthorize` nos controllers Java e em dependências `require_roles` no AI. A implementação também pode validar propriedade do paciente no serviço.

## OAuth Google

- `GET /api/v1/auth/oauth/google` inicia o fluxo;
- `GET /api/v1/auth/oauth/google/callback` recebe `code`, `state` ou `error`;
- credenciais são configuradas por `GOOGLE_*` ou `GOOGLE_CLIENT_*` no Compose;
- o callback frontend usa `FRONTEND_CALLBACK_URL`.

## Recuperação de senha

- `POST /forgot-password` cria uma solicitação;
- `POST /reset-password` recebe o token e nova senha;
- o token é armazenado como hash e expira em cerca de duas horas conforme implementação confirmada;
- o envio real por email depende da configuração do serviço de email.

## Senhas

- Senhas de usuário usam hash BCrypt;
- refresh tokens e reset tokens são armazenados como hash, não em texto puro;
- não há senha real a ser registrada nesta wiki.

## Propagação pelo Gateway

Além do bearer original, o Gateway adiciona headers de identidade para o downstream e um ID de correlation/request. O tracing preserva `X-Forwarded-For` e gera IDs quando não informados.

Arquivos-fonte: IAM Security/Auth, Gateway security filters e AI `make_auth_dependency`.

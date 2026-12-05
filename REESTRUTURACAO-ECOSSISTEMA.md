# dita-api-contract: nova versão do contrato do Dita

> **Fase:** F2c (e uma versão menor por fase seguinte) · **Depende de:** `dita_core` com os request specs
> rswag atualizados · **Data:** 25/11/2026
>
> Contexto: `../dita_core/REESTRUTURACAO-ECOSSISTEMA.md`. Este repositório só guarda o `openapi.yaml` gerado
> pelos request specs do `dita_core` e o publica para o web e o mobile (Kubb).

## 1. O que muda no contrato

- **Removido:** tudo de `/api/v1/auth/*` (sessões e senhas), `PATCH /api/v1/account/password`,
  `POST /api/v1/account/accept_terms`, `POST /api/v1/account/revoke_sessions`, `PATCH/DELETE /api/v1/account`.
- **Segurança:** esquema `bearerAuth` passa a descrever o **access token da conta Maaxis** (JWT emitido pelo
  Core, `aud = urn:maaxis:api:dita`). Parâmetro de cabeçalho `X-Org-Id` (uuid, id da organização no Core)
  declarado em todas as rotas que agem numa empresa (configurar no `spec/swagger_helper.rb` do `dita_core` como
  parâmetro reutilizável).
- **Novas rotas (F2c):** `GET /api/v1/me`; `POST /api/v1/organizations`; `POST
  /api/v1/organizations/{coreOrgId}/activate`; `GET /api/v1/companies/{companyId}/ai_settings`; `PUT/DELETE
  …/ai_settings/credential`; `POST …/ai_settings/credential/test`; `GET …/team`; `POST
  …/team/invitations`; `DELETE …/team/{coreUserId}`.
- **Esquemas:** erro `PLAN_LIMIT` (`code`, `feature`, `limit?`, `current?`), `ORG_SUSPENDED`,
  `APP_NOT_ACTIVE`, `NOT_A_MEMBER`; `Company` com `coreOrgId` e `plan`.
- F3: `catalog_categories` e campos novos de produto (`categoryId`, `kind`, `status: archived`). F4:
  `external_sales` no resumo. F5: Pix da parcela.

## 2. Versão

Mudança incompatível → **major**: `1.0.0` (o pacote está em `0.18.x`). `CHANGELOG.md` com a lista acima e o
guia de migração para os consumidores ("troque o login local pelo `src/auth/maaxis.ts`; envie `X-Org-Id`").
F3, F4 e F5 entram como versões menores (`1.1.0`, `1.2.0`, `1.3.0`).

## 3. Passos

1. No `dita_core`, rodar os request specs rswag e gerar o `openapi.yaml`.
2. Aqui: `scripts/sync-from-dita-core.sh`, revisar o diff (nenhuma rota de auth pode sobrar), atualizar
   `package.json`/`CHANGELOG.md`, tag.
3. No `dita_web` e no `dita_mobile`: atualizar a dependência e rodar o Kubb.

## 4. Pronto quando

Contrato `1.0.0` publicado sem nenhuma rota de senha, com `X-Org-Id` e os esquemas de erro novos, e os dois
consumidores compilando com ele.

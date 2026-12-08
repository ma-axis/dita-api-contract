# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/). Versionamento semântico:
**major** = rota removida ou campo obrigatório mudou de forma incompatível; **minor** = rota ou
campo novo (aditivo); **patch** = descrição/exemplo/correção sem mudar formato.

## [1.3.1] - 2026-12-09

Patch: o `openapi.yaml` passa a descrever `GET` e `DELETE /companies/{id}/orders/{order_id}/pix` e `POST …/orders/{order_id}/pix/send` (já existiam no servidor; a 1.3.0 só trazia o `POST`).
`dita_web` e `dita_mobile` chamavam essas três à mão e podem trocar pelo cliente gerado.

## [1.3.0] - 2026-12-09

Minor (F5): recebimentos pelo Mercado Pago da própria empresa (Pix de parcela e pedido, link de pagamento). Aditivo.
- **Pix:** `GET|POST|DELETE /companies/{id}/installments/{installment_id}/pix` e `POST …/pix/send`; o mesmo para `/orders/{order_id}/pix`.
  Corpo `PixCharge` (`status`: `creating|pending|paid|canceled|expired|failed|refunded`, `pix_copy_paste`, `pix_qr_base64`, `expires_at`, `paid_at`, `needs_attention`, `review_reason`…).
  `POST` aceita `{ document?, email? }` (201 criou, 200 reaproveitou); `DELETE` só administrador; `send` devolve 202.
- **Link de pagamento:** `GET|POST /companies/{id}/payment_links`, `GET …/{id}` (consulta o Core), `POST …/{id}/send` (só administrador cria).
- **Estado:** `Company` e `/me` ganham `payments { status, methods, enabled, links_enabled }`; `plan_features` ganha `payments_links`; `settings.notifications.payments_push`; `summary.pix_received`.
- **Erros:** `PLAN_LIMIT` com `feature = dita.payments` ou `payments.links`; 409 `ALREADY_PAID`, `NOT_PAYABLE`, `CHARGE_IN_PROGRESS`, `PIX_IN_PROGRESS`, `PIX_NOT_READY`, `NOT_OPEN`,
  `PAYMENTS_NOT_ACTIVE`, `LINK_NOT_ACTIVE`; 422 `PAYER_DOCUMENT_REQUIRED`, `PAYER_DOCUMENT_INVALID`, `PAYER_EMAIL_REQUIRED`, `PAYER_DATA_INCOMPLETE`, `AMOUNT_OUT_OF_RANGE`,
  `PIX_REFUSED`, `NOT_REACHABLE`, `CONVERSATION_MISMATCH`, `CONVERSATION_REQUIRED`, `NO_ACTING_USER`; 503 `PAYMENTS_UNAVAILABLE`.
- `POST /webhooks/axis-pay` existe no servidor mas é só do axis-pay (não é consumido pelos apps).
- Conferido a partir do `swagger.yaml` do `dita_core` (rswag, 0 falhas).

## [1.2.1] - 2026-12-08

Patch: o schema de `GET /companies/{id}/customers/{id}` passa a declarar `notes[] { id, body, source, created_at }` (já documentado na 1.2.0, mas ausente do `openapi.yaml`).
`dita_web` e `dita_mobile` podem trocar o `CustomerNoteDTO` escrito à mão pelo tipo gerado.

## [1.2.0] - 2026-12-08

Minor (F4): integrações cruzadas com MostraAi e Profyla. Aditivo; todas as rotas novas são de leitura e o atendente também lê.
- **Vendas no balcão (MostraAi):** `GET /companies/{id}/external_sales` (filtros `from`, `to`, `status=CLOSED`, paginação; `totals { count, total_cents }`) e `GET …/external_sales/{id}` (com itens).
  `GET /companies/{id}/summary` ganha `counter_sales_mostra_ai { label, count, total_cents, from, to }` e aceita `from`/`to`.
- **Agendamentos do MostraAi:** `GET /companies/{id}/customers/{customer_id}/external_appointments`.
- **Vagas do Profyla:** `GET /companies/{id}/job_openings` (`status`, `include_closed`).
- **Cliente:** `GET …/customers/{id}` ganha `notes[]` (`id`, `body`, `source`, `created_at`); o export ganha `notes` e `appointments`.
- Conferido a partir do `swagger.yaml` do `dita_core` (rswag, 0 falhas).

## [1.1.0] - 2026-12-08

Minor (F3): catálogo compartilhado com o Core (produtos e categorias vêm do catálogo da conta Maaxis, compartilhado com o MostraAi). Aditivo.
- **Novas rotas:** `GET/POST /companies/{id}/catalog_categories`, `PATCH/DELETE /companies/{id}/catalog_categories/{id}` (escrita só para administrador; `DELETE` arquiva).
- **`Product`:** ganha `kind`, `category_id`, `track_stock`, `stock_quantity` (texto decimal, saldo do Core), `unit`, `sold_out_until`, `duration_minutes`,
  `is_schedulable`, `sort_order`, `core_product_id`, `core_version`; `status` ganha `archived` e `source` ganha `core`.
- **Comportamento:** `DELETE /products/{id}` agora **arquiva** (204); `GET /products` esconde arquivados (use `include_archived=true` ou `status=archived`);
  `POST /imports/commit` devolve `rejected[]` por item e `403 PLAN_LIMIT` quando nada entrou por limite do plano.
- **Erros:** `PLAN_LIMIT` com `feature` `catalog.max_products`, `catalog.max_categories` ou `catalog.stock`; `MAAXIS_UNAVAILABLE` (503) quando o Core está fora (nada é gravado).
- **Atendente:** só administrador escreve produto e categoria (o Core confere o papel).
- Conferido a partir do `swagger.yaml` do `dita_core` (rswag, 0 falhas).

## [1.0.0] - 2026-12-07

**Major (F2c): o Dita passa a usar a conta Maaxis (login único).** Mudança incompatível para `dita_web` e `dita_mobile`.
- **Removido:** `/api/v1/auth/*` (sessões e senhas), `PATCH /account/password`, `POST /account/accept_terms`,
  `POST /account/revoke_sessions`, `PATCH/DELETE /account`. Sessão, senha, termos e exclusão de conta agora ficam no portal da conta Maaxis.
- **Segurança:** `bearer_auth` passa a ser o *access token* da conta Maaxis (JWT do Core, `aud = urn:maaxis:api:dita`).
  Todas as rotas que agem numa empresa aceitam o cabeçalho `X-Org-Id` (id da organização no Core); com mais de uma empresa e sem o cabeçalho a resposta é `400 ORG_REQUIRED`.
- **Novas rotas:** `GET /me`; `POST /organizations`; `POST /organizations/{core_org_id}/activate`; equipe (`GET /companies/{id}/team`,
  `POST …/team/invitations`, `DELETE …/team/{core_user_id}`); IA própria do cliente (`GET /companies/{id}/ai_settings`,
  `PUT/DELETE …/ai_settings/credential`, `POST …/ai_settings/credential/test`).
- **Erros:** `UNAUTHENTICATED`, `ACCOUNT_DISABLED`, `NOT_A_MEMBER`, `FORBIDDEN`, `PLAN_LIMIT` (`feature`, `limit?`, `current?`), `APP_NOT_ACTIVE`,
  `ORG_SUSPENDED`, `ORG_REQUIRED`, `USE_PORTAL`, `MAAXIS_UNAVAILABLE`.
- **`Company`:** ganha `core_org_id`, `org_status`, `app_active`, `plan` e `plan_features`; perde `active` e `plan_id`.
- **Guia de migração:** troque o login local pelo fluxo OIDC (PKCE) da conta Maaxis (`src/auth/maaxis.ts`, padrão do `rasttro-web`);
  envie `Authorization: Bearer` e `X-Org-Id` em todas as chamadas de empresa; trate `PLAN_LIMIT` ("Disponível com o Suporte Axis") e `APP_NOT_ACTIVE` ("Ativar").
- Conferido a partir do `swagger.yaml` do `dita_core` (rswag, 0 falhas).

## [0.20.0] - 2026-11-05

Minor: atendimento em trilhos, orçamento, cobrança recorrente e lembretes (ver `PLANO_TRILHOS_E_SERVICOS.md`).
- **Perguntas sem resposta:** `GET /companies/{id}/unanswered_questions`, `POST …/{id}/answer` (vira pergunta frequente) e
  `POST …/{id}/dismiss`.
- **Orçamento:** `Product` ganha `price_mode` (`fixed` ou `quote`) e `price_from`; `Order` ganha `pricing_status`
  (`awaiting_quote`, `quoted`, `accepted`, `declined`, `expired`), `quoted_at` e `quote_expires_at`; novos
  `POST /companies/{id}/orders/{id}/quote` (preços dos itens, taxa opcional, aviso ao cliente) e `POST …/quote/accept`;
  `GET /orders` aceita `pricing_status`; `GET /summary` ganha `quotes_to_answer`.
- **Cobrança recorrente:** `GET/POST /companies/{id}/recurring_charges`, `GET/PATCH …/{id}`, `POST …/{id}/pause|resume|end|skip_next`;
  `Order` ganha `recurring_charge_id` e `period_start`; o cliente ganha `recurring_charges` no detalhe.
- **Lembretes:** `GET /companies/{id}/reminder_presets`, `GET/POST /reminder_templates`, `PATCH/DELETE …/{id}`,
  `POST …/{id}/activate` (clientes ou etiqueta), `GET …/{id}/report?cycle=`, `PATCH/DELETE /customer_reminders/{id}`,
  `GET /customers/{id}/reminders`; `Customer` ganha `tags` (filtro `GET /customers?tag=`); `GET /summary` ganha
  `reminder_cycles`; `settings.features.reminders` e `settings.notifications.reminders_push` na empresa.

## [0.19.0] - 2026-10-28

Minor: conectar o WhatsApp pelo código de pareamento. `POST /companies/{id}/whatsapp/connect` aceita `number` (WhatsApp do
negócio, com DDD) e a resposta ganha `pairing_code` (8 letras para digitar no WhatsApp em Aparelhos conectados → Conectar
com número de telefone). Sem `number`, continua só o QR.

## [0.18.0] - 2026-10-27

Minor: Novidades do Painel de Controle. Novos `GET /companies/{id}/novidades?placement=` (placements `web.dashboard`,
`web.novidades`, `mobile.home`, `mobile.novidades`; repassa o feed do painel com cache de 5 min e responde lista vazia se ele
falhar) e `POST /companies/{id}/novidades/events` (impressões e cliques, `202`). Schema `Novidade` segue o contrato do feed
(`painel-controle-server/docs/feed-openapi.yaml`): campos e `kind` desconhecidos devem ser ignorados.

## [0.17.0] - 2026-10-27

Minor: pedidos de teste do simulador. `Order` ganha `simulated` (pedido feito no simulador do painel; fica fora de "A receber",
relatórios, estoque, cobrança e avisos ao dono). `GET /companies/{id}/orders` passa a listar só os pedidos reais; com
`simulated=true`, lista só os de teste.

## [0.16.0] - 2026-10-27

Minor: base do app mobile. Novos `GET /companies/{id}/summary` (contagens do Início e dos selos: conversas esperando,
entregas a confirmar, atrasos de hoje, rascunhos), `POST /account/devices` e `DELETE /account/devices/{token}` (aparelho
que recebe avisos no celular, token do Expo codificado na URL). `Company` ganha `quick_replies` (respostas rápidas, padrão da
loja até o dono editar) e `settings.quick_replies`; `settings.notifications` ganha `handoff_push`, `new_order_push`,
`media_push` e `whatsapp_disconnected_push` (avisos no celular, ligados por padrão).

## [0.15.0] - 2026-10-25

Minor: `Company.settings.ignored_numbers` (números que o Dita não responde). Aceita número com ou sem DDI e formatação;
a API guarda só dígitos com 55 na frente, ou o identificador `@lid`. Enviar a lista substitui a anterior; número inválido
devolve 422.

## [0.15.0] - 2026-10-25

Minor: estoque reservado e texto do cliente identificado. `Order` ganha `stock_applied_at` (o estoque é baixado no primeiro
pagamento confirmado e devolvido se o pedido for cancelado); o detalhe do produto devolve `reserved_quantity`. O detalhe
do cliente ganha `name_from_whatsapp`, e o cliente dentro da conversa e do pedido ganha `whatsapp_lid`.

## [0.14.0] - 2026-10-24

Minor: ramo do comércio. `PATCH /onboarding` aceita `business_branch` (o ramo exato escolhido no assistente, ex.: "Barbearia",
"Hamburgueria"; fica em `onboarding.business_branch` e entra no contexto da IA). `GET /presets` devolve `branches`
(`{ name, kit }`, com `kit: null` quando o ramo ainda não tem lista pronta) e sete kits novos (`agua_gas`, `acai`, `marmita`,
`padaria`, `acougue`, `loja`, `personalizados`); `GET /onboarding` devolve `business_branch`. As respostas desses endpoints
seguem sem schema no contrato (chamadas escritas à mão nos frontends).

## [0.13.0] - 2026-10-25

Removido: `Product.ai_instructions` ("Instruções para a IA") saiu da resposta e do corpo de criar e atualizar produto. O que o
Dita pergunta ao cliente fica nas perguntas do produto (motor de pedidos) ou nos requisitos; informação extra vai em
`long_desc`. Nenhum app consome o campo pelo cliente gerado.

## [0.12.0] - 2026-10-25

Minor: perguntas do produto genéricas. Novo `POST /products/{id}/own_questions` (separa as perguntas para o produto,
criando um conjunto só dele quando estavam compartilhadas) e documentação de `POST /products/{id}/duplicate` e
`PATCH /products/bulk`, que já existiam desde a 0.11.0 sem estar no contrato. O tipo de produto no detalhe do produto ganha
`shared_with` e `shared_count`. Os modelos globais (Pizza, Bebida com sabor etc.) deixaram de existir: `system` continua no
formato, mas vem sempre `false`. `/presets` devolve só as perguntas e listas que servem ao ramo da empresa.

## [0.11.0] - 2026-10-25

Minor: "pronto em minutos". Novos endpoints de kits (`/presets`, `/presets/kits/{kit}`, `/presets/questions/{question}`,
`/presets/neighborhoods`), onboarding (`/onboarding`), importação de lista (`/imports`, `/imports/commit`) e de produto
(`/products/{id}/duplicate`, `/products/bulk`). `Product` ganha `status` (`active`/`draft`), `source` e `sold_out_until`
("acabou hoje"); `Company` ganha `business_template` e `city`. Os endpoints novos ainda são consumidos por chamadas
escritas à mão nos frontends. Também: `POST /orders/{id}/confirm_delivery` (o atendente confirma a entrega e o valor, ou passa
para retirada, de um pedido pré-solicitado) e `Conversation.pending_delivery_order`.

## [0.10.0] - 2026-10-25

Minor: motor de vendas. Novos endpoints de tipos de produto (`/companies/{id}/product_types`, `/fields`,
`/duplicate`), conjuntos de campos (`/field_sets`) e simulador (`/simulator`, `/simulator/messages`).
`Product` ganha `product_type_id`, `unit`, `aliases`, `stock_quantity`, `extra_field_set_ids` e
`specifications`; o detalhe do produto devolve `product_type` com os campos. `Order` ganha `order_items` e
`checkout`; `Company` ganha `checkout_settings` e o recurso `sales_engine` em `settings.features`.
Os endpoints novos ainda são consumidos por chamadas escritas à mão nos frontends.

## [0.9.0] - 2026-10-24

Minor: novo `DELETE /conversations/{id}` — exclui a conversa do Dita com as mensagens e os orçamentos que não
viraram pedido (204). Conversa que gerou pedido não pode ser excluída (422 com `error`). Não afeta o WhatsApp
nem o cadastro do cliente.

## [0.8.0] - 2026-10-17

Minor (com remoção): `POST /auth/signup` foi removido; contas passam a ser criadas por outro painel, fora do
Dita. Novo `POST /support_requests` (autenticado, 5 por hora por usuário) para abrir chamado de suporte;
devolve `id` e `protocol`. `Company.settings.notifications` aceita `quota_email`, `whatsapp_disconnected_email`
e `new_order_email`, além de `handoff_email` (que agora vale `true` por padrão quando ausente).

## [0.7.0] - 2026-10-11

Minor: campos novos para LGPD, plano e privacidade. `POST /auth/signup` exige `accept_terms`; o usuário
(`user`) das respostas de auth ganha `terms_outdated`; `Company` ganha `plan` e `period_ends_at`;
`Customer` (detalhe) ganha `anonymized_at`, `reminders_opted_out_at` e `conversations`; o `role` das
mensagens ganha o valor `human` (mensagem enviada pelo dono). Os endpoints novos (`/account`, `faq_items`,
`requirements`, `cancel`, `take_over`, `resume_bot`, `messages`, `export`, `anonymize`, `reminders`) ainda
não estão documentados no contrato — são consumidos por chamadas escritas à mão nos frontends.

## [0.6.0] - 2026-09-27

Minor: `Company` ganha `description` (nullable) — contexto livre da empresa usado como base pro
prompt de sistema da IA (`GenerateResponseService`), além do nome. `PATCH /companies/{id}` aceita
`description` no corpo.

## [0.5.0] - 2026-09-18

Minor: `Company.settings` ganha forma real — antes era `{ nullable: true }` solto (jsonb sem
tipagem nenhuma no contrato), agora documenta `settings.features` (`ai_response`,
`reminders_due_soon`, `collections_overdue`, todos boolean/nullable) — os três subprodutos
ativáveis por empresa (responder automaticamente, lembrete de vencimento próximo, cobrança de
atraso). `PATCH /companies/{id}` aceita `settings.features` no corpo.

## [0.4.1] - 2026-09-15

Minor: `GET /companies/{company_id}/orders` (index/listagem) passa a incluir `contract` também —
antes só o `show` de um pedido trazia isso. Necessário pra tela de pedidos mostrar/anexar o
contrato assinado sem uma chamada extra por pedido.

## [0.4.0] - 2026-09-11

Minor: anexos (Active Storage) em Contract e Installment, e rota nova de "atrasos do dia".

- Contract ganha `file_url`/`file_filename`/`file_content_type` (o PDF/imagem assinado); `content`
  deixa de ser obrigatório (`required`) — agora é válido ter só o arquivo, sem texto digitado.
- Installment ganha `receipt_url`/`receipt_filename`/`receipt_content_type` (comprovante de
  pagamento).
- Rota nova `GET /companies/{company_id}/reports/overdue_installments`: lista as parcelas
  vencidas (pending ou overdue com due_date no passado) ordenadas por vencimento, cada uma com o
  pedido e o cliente embutidos — alimenta a seção "Atrasos do dia" do dashboard.
- Upload dos arquivos em si é multipart (`POST .../contract` e `PATCH .../installments/:id/pay`
  aceitam `file`/`receipt` opcionais) e continua fora deste contrato, mesmo motivo de sempre
  (rswag não documenta corpo multipart).

## [0.3.7] - 2026-09-10

Patch: `status` de Conversation deixa de ser `nullable` — a state machine (AASM) sempre define um
estado inicial (`unassigned`) na criação, nunca fica null de verdade.

## [0.3.6] - 2026-09-10

Patch: request bodies de Auth (sign_in, signup, password forgot/reset) tinham todos os campos
opcionais — nenhum tinha `required`, então o Kubb gerava `user?: {email?: string; ...}` mesmo
sendo campos obrigatórios de verdade nos controllers. Completado `required` em todos os quatro.

## [0.3.5] - 2026-09-10

Patch: dois problemas achados ao migrar o frontend pros tipos gerados (dita_web). (1)
`created_at`/`updated_at` viravam `unknown`/opcional em quase todo model (Order, Installment,
Contract, ContractTemplate, ProductRequirement, Product, Company, Conversation) — as colunas são
`null: false` no banco (timestamps padrão do Rails), agora `required` em todos os schemas. (2) O
relatório de adimplência (`GET .../reports/delinquency`) tinha `total_receivable`/`total_overdue`/
`total_paid` sem tipo nenhum (`schema` vazio, gerava `unknown`) — são `BigDecimal` de um `.sum(...)`
que o Rails serializa como string no JSON (confirmado rodando o service de verdade), agora
`type: string`. `paid_installments_count`/`paid_on_time_count` também viram `required` (sempre
presentes, só não estavam declarados).

## [0.3.4] - 2026-09-10

Patch: `created_at` do Customer (index/show/create/update) passa de opcional pra `required` —
`customers.created_at` é `null: false` no banco, sempre presente na resposta.

## [0.3.3] - 2026-09-10

Patch: `role`/`content`/`created_at` das mensagens (dentro de Conversation) passam de opcionais e
`role`/`content` de nullable pra `required` e não-nulos, e `role` ganha `enum` (`user`/`assistant`).
A coluna no banco permite null, mas todo caminho de criação de mensagem no código sempre define os
três campos — o contrato estava mais frouxo do que o comportamento real da aplicação.

## [0.3.2] - 2026-09-10

Patch: `customer` (em Order e Conversation, quando incluído) e `installments` (em Order, quando
incluído) passam de opcionais pra `required` — ambas as associações são `belongs_to`/`has_many`
não-nulas no schema real (`orders.customer_id`/`conversations.customer_id` são `null: false`), e
sempre vêm presentes na serialização, então o contrato estava mais frouxo do que a API de verdade.

## [0.3.1] - 2026-09-10

Patch: `whatsapp_status` nas respostas de `connect`/`status`/`disconnect` do WhatsApp também ganha
`enum` (o mesmo campo já tinha ganhado em Company na v0.2.1, mas essas três respostas específicas
ficaram de fora). `qrcode.base64`/`qrcode.code` passam a ser `required` dentro do objeto (sempre
vêm juntos na resposta real da Evolution API).

## [0.3.0] - 2026-09-10

Schemas de **request body** completos — mesmo problema da v0.2.0, mas do lado do que a API aceita:
vários `parameter :body` só declaravam os campos que aquele teste específico mandava, não todos os
campos que o controller realmente aceita (`strong_parameters#permit`). Ex.: `PATCH /companies/:id`
só documentava `name`, mas o controller aceita `document/phone/active/evolution_instance_name/
default_late_interest_rate/default_interest_period` também. Completado em Companies, Products,
Customers, ContractTemplates, Orders e OrderContracts. Minor: só torna aceitável no contrato o que
a API já aceitava de verdade.

## [0.2.1] - 2026-09-10

Patch: `whatsapp_status`, `default_interest_period` (Company) e `interest_period` (Order) ganham
`enum` no schema — antes eram `string` genérico, agora viram union type de verdade nos tipos
gerados (`'not_connected' | 'connecting' | 'connected'` etc.), igual o que os DTOs escritos à mão
já tinham. Nenhum formato de rota mudou.

## [0.2.0] - 2026-09-10

Schemas de resposta completos — na v0.1.0, só 3 de ~43 respostas declaravam `schema` (o resto só
validava status HTTP via `run_test!`, sem capturar a forma no contrato), o que fazia o Kubb gerar
`unknown` pra maioria dos endpoints de escrita/detalhe. Adicionado `schema` a todas as respostas
que faltavam, com validação real (rswag valida a resposta de verdade contra o schema declarado —
não é documentação solta). Minor porque é conteúdo novo no contrato (campos que já existiam na API
real, só não estavam documentados), não muda nenhum formato já documentado.

## [0.1.0] - 2026-09-09

Primeira versão. Contrato gerado a partir da suíte de request specs (rswag) do `dita_core`
existente até esta data — 21 rotas, 12 controllers (Auth, Companies, Products, Customers, Orders,
Installments, ContractTemplates, OrderContracts, Whatsapp, Reports, Conversations).

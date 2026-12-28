<div align="center">

# 🐾 Pet Oasis

**API REST de um pet shop online - autenticação, autorização RBAC e gestão de usuários construídas do zero, com TDD.**

[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node](https://img.shields.io/badge/Node-24-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Zod](https://img.shields.io/badge/Zod-4-3E67B1?logo=zod&logoColor=white)](https://zod.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-1367%20testes-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?logo=openapiinitiative&logoColor=white)](https://spec.openapis.org/oas/v3.1.0)
[![License](https://img.shields.io/badge/license-MIT-blue)](#licença)

### [🚀 Explorar a API ao vivo](https://pet-oasis-api.maiahub.com.br/reference)

*Documentação interativa, com "try it" — sem instalar nada.*

<br>

<!-- Demonstração: login com o usuário demo → GET /users (200) → DELETE /users/:id (403) -->
<img src="docs/assets/demo.gif" alt="Login com o usuário demo na referência Scalar: leitura responde 200, escrita responde 403" width="820">

</div>

---

## O que é

Uma API REST de pet shop levada a sério: modelagem de domínio, camadas rígidas, testes escritos antes do código e cada decisão de arquitetura registrada por escrito.

O projeto tem dois propósitos que se reforçam. É uma **aplicação real** — a fundação de autenticação, autorização e gestão de usuários já está completa e no ar. E é um **veículo de aprendizado deliberado** de TDD e clean code: nenhuma feature entra sem teste que a guie, e o *porquê* de cada escolha vive nos [ADRs](docs/adr/) — um por decisão, indexados em [`docs/adr/README.md`](docs/adr/README.md) —, não só na cabeça de quem escreveu.

O **Ciclo 1** — a fundação — está concluído: autenticação com refresh rotativo, RBAC com overrides por usuário, perfis, verificação de email, banimento e recuperação de senha. O **Ciclo 2** abre o domínio do pet shop em si.

---

## 🚀 Experimente agora

A API está no ar em **[pet-oasis-api.maiahub.com.br](https://pet-oasis-api.maiahub.com.br/reference)**.

| Recurso | Link |
|---|---|
| 📖 Referência interativa ([Scalar](https://scalar.com), com "try it") | **[/reference](https://pet-oasis-api.maiahub.com.br/reference)** |
| 📄 Spec OpenAPI 3.1 (gerada dos próprios schemas Zod) | [/openapi.json](https://pet-oasis-api.maiahub.com.br/openapi.json) |
| ❤️ Health check | [/api/v1/status](https://pet-oasis-api.maiahub.com.br/api/v1/status) |

Ambas as rotas de documentação são públicas. Abaixo, três roteiros para ver o sistema funcionando de verdade — não só a lista de endpoints.

<br>

### 🅰️ Roteiro A — ver o RBAC decidindo, ao vivo (30 segundos)

Existe um usuário público **read-only** com permissão de leitura de *administrador*: ele enxerga tudo, e não pode alterar nada.

| Campo | Valor |
|---|---|
| Email | `demo@petoasis.dev` |
| Senha | `DemoOasis2026!` |

O ambiente demo é resetado diariamente às **04:00 UTC** (dados de teste voltam ao estado inicial) — é higiene do deploy de portfólio, não o que garante o read-only (isso é o RBAC acima).

O usuário demo é isento do account lockout (a role `demo` a identifica): como a senha acima é pública, travá-lo por tentativas erradas travaria o acesso de **todo mundo**, não protegeria credencial nenhuma. O rate limit por IP continua valendo normalmente.

1. Abra a **[referência interativa](https://pet-oasis-api.maiahub.com.br/reference)**.
2. Chame `POST /auth/login` com as credenciais acima e copie o `accessToken` da resposta.
3. Cole o token no botão **Authorize** (canto superior) — a partir daí todas as chamadas vão autenticadas.
4. Agora provoque a autorização:
   - `GET /users` → **200**, a lista inteira de usuários.
   - `GET /users/:id/permissions` → **200**, as features efetivas daquele usuário.
   - `DELETE /users/:id` → **403**, com mensagem e ação sugerida.

O 403 não é um endpoint travado: é o mesmo motor de permissões calculando, em runtime, que a role `demo` agrega features de leitura e nenhuma de escrita. Trocar a role do usuário muda a resposta — sem tocar em uma linha de código.

<details>
<summary><b>Prefere o terminal?</b></summary>

```bash
BASE=https://pet-oasis-api.maiahub.com.br/api/v1

TOKEN=$(curl -s -X POST $BASE/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@petoasis.dev","password":"DemoOasis2026!"}' \
  | grep -o '"accessToken":"[^"]*' | cut -d'"' -f4)

curl -s $BASE/users -H "Authorization: Bearer $TOKEN" -o /dev/null -w "GET  /users → %{http_code}\n"
curl -s -X DELETE $BASE/users/qualquer-id -H "Authorization: Bearer $TOKEN" -o /dev/null -w "DEL  /users → %{http_code}\n"
```

</details>

<br>

### 🅱️ Roteiro B — criar seu próprio usuário, do zero ao `/me`

O ciclo completo de onboarding funciona ponta a ponta em produção, com email real (via [Resend](https://resend.com)).

1. **`POST /auth/signup`** — nome, CPF, email, telefone e senha. Nasce um usuário com perfil *customer*, role `customer` e status **`PENDING`**.
2. **Confira seu email.** Chega uma mensagem de verificação com um link.

   > ℹ️ **O link vai levar a uma página que não existe — e isso é esperado.** Este projeto é **backend-only**; o front que consumiria a API ainda não foi escrito, e o link aponta para a rota que ele *terá*. Copie o valor do parâmetro `token` da URL:
   >
   > `…/verify-email?token=`**`7ce85bee0368…`** ← é essa parte que você usa.

3. **`POST /auth/verify-email`** com `{ "token": "<o token copiado>" }` → **204**. Seu usuário vira **`ACTIVE`**.
4. **`POST /auth/login`** → recebe o `accessToken` (JWT de 15 min) e um cookie httpOnly com o refresh token.
5. **`GET /me`** → seu perfil, suas roles e a lista de features efetivas calculadas para você.

Dali em diante dá para explorar o resto: `GET /auth/sessions` lista suas sessões vivas, `POST /auth/refresh` rotaciona o par de tokens, `POST /auth/change-password` troca a senha e derruba todas as sessões, `DELETE /auth/sessions/:id` revoga uma sessão específica.

> Tentar `GET /users` com esse usuário responde **403** — um cliente não tem `read:user:others`. É o RBAC de novo, agora do outro lado do balcão.

<br>

### 🅲 Roteiro C — a vitrine pública, sem usuário nenhum

O catálogo responde **sem token**: um e-commerce vive de quem chega pelo Google antes de ter cadastro. Cole no terminal — não precisa de login:

```bash
BASE=https://pet-oasis-api.maiahub.com.br/api/v1

# 1. A vitrine, anônima
curl -s "$BASE/products?limit=3" | head -c 600

# 2. Busca com erro de digitação — "golen" acha "Ração Golden"
curl -s "$BASE/products?q=racao%20golen" | grep -o '"search":{[^}]*}'

# 3. O detalhe, pelo slug (o path aceita id OU slug)
curl -s "$BASE/products/racao-golden-formula-caes-adultos-frango-e-arroz" | head -c 400
```

O passo 2 devolve `{"q":"racao golen","applied":"racao golden"}`: a palavra que não existe no dicionário do catálogo é trocada pela mais parecida antes da busca rodar — e **só** ela, porque a query é um "E" e corrigir a palavra certa estragaria o resultado. É Postgres puro (`tsvector` + `unaccent` + `pg_trgm`), sem motor de busca externo.

Agora repita o passo 1 **com** o token do usuário demo do Roteiro A:

```bash
curl -s "$BASE/products?limit=3" -H "Authorization: Bearer $TOKEN" | head -c 600
```

A rota é a mesma e o corpo é outro: aparecem `status`, `stockQuantity` exato e `costCents`. Não é um endpoint diferente para staff — é a **mesma** rota escolhendo a view pela feature efetiva de quem pergunta, com a whitelist do presenter derrubando o que o ator não pode ver. O visitante anônimo recebe preço e um booleano `inStock`; ele nunca vê a margem.

---

## O que a API faz hoje

<table>
<tr><td width="50%" valign="top">

### 🔐 Autenticação
- **Access token JWT** (15 min), validado localmente por assinatura — sem ida ao banco a cada request.
- **Refresh token opaco e rotativo**, guardado apenas como hash, em cookie httpOnly. Cada rotação queima o anterior.
- **Detecção de roubo por reuso**: se um refresh já consumido reaparece, *todas* as sessões do usuário morrem na hora.
- Sessões vivas listáveis e revogáveis individualmente.
- Respostas propositalmente genéricas nos caminhos de falha — não vazam qual checagem falhou.

</td><td width="50%" valign="top">

### 🛡️ Autorização (RBAC + overrides)
- **Roles agregam features**; são definidas em código e semeadas (`customer`, `attendant`, `stockist`, `catalog-manager`, `manager`, `admin`, `demo`).
- **`UserFeature` guarda só exceções** — grant ou deny, nunca cópias do conjunto da role. O override pendura na **atribuição de role** (`(user, role, feature)`), não no usuário: perder a role mata o ajuste fino dela, e um ex-estoquista não sai carregando a permissão de estoquista.
- Features efetivas computadas em runtime por uma função pura: `(⋃ roles ∪ grants) − denies`, com `*` = admin.
- **Não-escalação**: mexer nas features de permissão exige ser admin de fato, não só ter a feature.
- **Autorização antes da busca** — 403 vence 404, para não usar o código de erro como oráculo de existência.

</td></tr>
<tr><td width="50%" valign="top">

### 👤 Usuários e perfis
- CRUD completo, com **soft delete** preservando histórico para auditoria.
- Todo usuário tem ao menos um perfil (*customer* e/ou *employee*), definido pela presença da relação — não por um campo "tipo".
- Perfis criados/removidos em transação; o último perfil ativo não pode ser removido.
- Roles são validadas contra o perfil (`appliesTo`): não dá para dar a role `manager` a quem não é funcionário.
- **Deletar cascateia** — usuário → perfis → roles → overrides, com um único timestamp por transação. Nunca sobra filho ativo de pai morto.
- **E tem volta**: perfil e usuário soft-deletados são reativáveis; as roles voltam por correlação de data, os overrides **nunca** voltam sozinhos (restaurar concede autoridade, e isso é sempre ação consciente).

</td><td width="50%" valign="top">

### ✉️ Ciclo de vida do usuário
- **Verificação de email obrigatória**: `PENDING → ACTIVE`, com reenvio.
- **Recuperação de senha** por token de uso único, e troca de senha logado exigindo a senha atual — ambas invalidam todas as sessões.
- **Banimento** ortogonal ao status (`bannedAt`/`bannedBy`/`banReason`), derrubando as sessões do alvo.
- **Usuário excluído pode voltar** — pelo próprio dono (o signup detecta e dispara o fluxo) ou por um admin; nos dois casos quem conclui é o dono, provando posse do email e definindo senha nova.
- Endpoints públicos sensíveis respondem sempre igual, existindo o email ou não (sem enumeração de usuários).

</td></tr>
<tr><td width="50%" valign="top">

### 🐾 Pets
- Pet pertence ao **cliente**, não ao usuário: a coleção é `/customers/:customerId/pets`, e o item é plano (`/pets/:petId`), porque o id é global.
- **Escopo próprio × escopo de balcão**: as mesmas rotas servem o dono (`manage:pet`) e o atendimento (`manage:pet:others`), e quem separa é o service. Sem `:others`, alvo inexistente responde **403** — distinguir 403 de 404 ali transformaria a rota em oráculo de existência.
- **Falecimento não é exclusão**: `deceasedAt` é rota própria e idempotente; o pet falecido continua na lista do dono, porque o histórico clínico segue válido.
- Espécie é enum fechado **sem "outro"**; só cão e gato exigem raça, e as demais espécies a proíbem — as 142 raças são catálogo curado, nunca consulta a API externa em runtime.

</td><td width="50%" valign="top">

### 🛒 Catálogo
- **`Product` é identidade comercial, `ProductVariant` é o que se vende** (SKU, preço, estoque). Nunca produto plano: produto "sem variação" ganha uma variante default, e não existe o caminho duplo "produto com preço próprio × produto com variantes".
- **Categoria é função, espécie é faceta.** Uma cama serve cão e gato, então espécie é `targetSpecies[]` no produto, não um nível da árvore que duplicaria toda folha.
- **A vitrine é pública** e a *forma* da resposta muda com a feature efetiva: preço e `inStock` para o visitante; `status` e estoque exato com `read:product:internal`; `costCents` com `read:product:cost`.
- **Busca com tolerância a erro de digitação** em Postgres puro (`tsvector` + `unaccent` + `pg_trgm`): a palavra fora do dicionário é reescrita antes da consulta, e o SQL cru só ranqueia — a visibilidade continua saindo do mesmo filtro da listagem.
- **Upload atrás de um adaptador de storage**: o banco guarda a chave, nunca a URL; dois derivados WebP por imagem; EXIF (e geolocalização) removidos.

</td></tr>
</table>

📋 O índice completo de rotas está em [`docs/reference/endpoints.md`](docs/reference/endpoints.md) — e o contrato formal, sempre atualizado, é o próprio [`/openapi.json`](https://pet-oasis-api.maiahub.com.br/openapi.json).

---

## Como foi construído

### Camadas rígidas, sem atalhos

```
route → controller (parse Zod) → service (regras de negócio) → repository (Prisma)
                                                                      ↓
                                                        presenter (whitelist Zod)
```

Cada camada só conversa com a adjacente. O **repository** é a única que toca o Prisma; o **controller** só valida a entrada, chama o service e responde; o **service** concentra as regras. O **presenter** monta cada view por whitelist declarada em Zod — `passwordHash` e `tokenHash` não têm como vazar, porque nunca estão na lista.

### Decisões que valem o olhar

| Decisão | Por quê |
|---|---|
| Access JWT curto + refresh opaco rotativo | Elimina a consulta ao banco em todo request autenticado, sem abrir mão de poder revogar sessões. |
| `authenticate` por grupo de rota, não global | Um middleware global derrubava `/auth/refresh` com 401 — justamente o endpoint cujo propósito é recuperar acesso com o access token expirado. |
| Features efetivas computadas, nunca materializadas | Mudar a role de alguém reflete no próximo request; não existe estado duplicado para sair de sincronia. |
| Soft delete em usuários, perfis e vínculos | Vendas e pedidos (Ciclo 2) precisam do histórico íntegro — quem atendeu, com qual permissão, quando. |
| Erros por *factory*, `throw` explícito no call site | Sem controle de fluxo escondido: dá para ler o service e saber exatamente onde a requisição termina. |
| Dinheiro em **inteiro-centavos**, nunca `Decimal` ou float | Aritmética inteira não tem erro de arredondamento, e o `Decimal` do Prisma não vaza para a serialização nem para os schemas Zod. Peso segue o mesmo racional, em gramas. |
| Busca textual no **Postgres**, não em Meilisearch/Typesense | Tolerância a erro de digitação sem somar um serviço com estado próprio para manter sincronizado. O custo assumido é conhecido e está escrito: o dicionário de lexemas é materializado, então palavra nova só corrige typo depois do refresh. |
| OpenAPI gerado dos schemas Zod | Fonte única de verdade. A doc não tem como divergir da validação, porque é a validação. |

O raciocínio longo de cada uma está nos [ADRs](docs/adr/), um por decisão, indexados por tema em [`docs/adr/README.md`](docs/adr/README.md).

### Testes antes do código

Toda feature nasce de um teste que falha. A suíte tem **1193 testes** (Vitest + Supertest + Faker) rodando contra um Postgres e um Redis reais e isolados, subidos e derrubados pelo próprio `pnpm test` — integração de verdade, não mocks de banco ou de infra. `tsc --noEmit` e Biome fazem parte do fecho de qualquer tarefa.

### Disciplina de processo

Cada fase do roadmap tem sua branch, cada feature a sua, e nada é desenvolvido direto na `main`. O estado e a ordem das tarefas vivem em [`docs/todo.md`](../../docs/todo.md); os commits são atômicos, seguem Conventional Commits com escopo (lintados no hook e no CI) e descrevem a mudança, não o arquivo. Todo PR e todo push em `dev`/`main` passam pelo CI do monorepo (typecheck, lint e a suíte só do que foi afetado; `docs:check` do repo inteiro) — a fase só chega à `dev`, e a `dev` à `main`, com o PR verde.

---

## Rodar localmente

Sobe inteiro com Docker — banco, Redis, mail-catcher e a API (serviço `api` do Compose, container `pet-oasis-dev-api`) com hot-reload. A API é um projeto do monorepo `pet-oasis` (pnpm workspaces) e vive em `apps/api`; os scripts dela rodam de lá — ou da raiz, com `pnpm --filter api <script>`:

```bash
git clone https://github.com/rafaelmaia23/pet-oasis.git && cd pet-oasis/apps/api
cp .env.example .env.development   # preencha JWT_SECRET e PEPPER (≥ 32 chars cada)
pnpm run dev
```

API em `http://localhost:3000/api/v1`, referência interativa em `/reference` e os emails de verificação caindo no [Mailpit](https://mailpit.axllent.org/) em `http://localhost:8025`.

📘 **Passo a passo completo, comandos e fluxo de contribuição:** [`docs/guides/dev.md`](docs/guides/dev.md)
🚢 **Deploy da API em produção (VPS ARM64):** [`docs/guides/deploy.md`](docs/guides/deploy.md) — o do stack inteiro é o [da raiz](../../docs/guides/deploy.md)

Há também uma coleção [Bruno](https://www.usebruno.com/) versionada em [`api-collection/`](api-collection/), organizada por módulo, com environments `local` e `prod` e o login já encadeando o token nas demais requests.

### Dados de exemplo (seed)

Além do catálogo de referência (roles/features, sempre semeado), o seed pode povoar dev e o próprio demo público com dados fictícios:

- **`SEED_FAKE_DATA=true`** — 20 usuários fake (customers, employees, híbridos customer+employee, e cenários de banido/pendente-de-verificação/soft-deletado), todos com a mesma senha conhecida (`SEED_FAKE_USER_PASSWORD`, default `FakeOasis2026!`) — dá para logar como qualquer um pra explorar RBAC e soft delete na prática. Ligado por padrão em dev **e** no demo público.
- **`SEED_ADMIN_USER=true`** — um usuário de teste com acesso total (role `admin`, diferente do usuário demo read-only), credenciais em `SEED_ADMIN_EMAIL`/`SEED_ADMIN_PASSWORD`. **Só em dev** — nunca ligado no demo público, para não expor um usuário de escrita irrestrita na internet.
- **`SEED_FAKE_DATA=true`** — o domínio inteiro povoado: 9 marcas, 20 categorias em 3 níveis, 8 tags, 35 produtos (51 variantes, com imagem) e 15 pets em 12 donos, mais um funcionário por role nova. O dataset é escolhido por **cobertura de cenário**, não por volume: existe produto em rascunho, produto descontinuado, variante esgotada e categoria no terceiro nível porque cada um deles é o que faz um filtro, uma view ou um limite serem demonstráveis. Nomes e marcas são reais e em português — a busca com tolerância a erro só se demonstra sobre palavras que existem.

Ambos são idempotentes (`pnpm run db:seed` não duplica nada) e restaurados todo dia pelo reset do ambiente demo.

---

## Roadmap

**Ciclo 1 — Fundação** ✅ *concluído*

| | Fase | Entrega |
|---|---|---|
| ✅ | 2 | Autorização RBAC, CRUD de usuários e perfis |
| ✅ | 3 | Auth com access JWT + refresh opaco rotativo |
| ✅ | 4 | Email, status de usuário, recuperação de senha e banimento |
| ✅ | 5 | OpenAPI + Scalar, coleção Bruno, containerização |
| ✅ | 6 | Ambientes dev/test/prod, deploy e graceful shutdown |
| ✅ | 7 | Hardening: rate limiting, account lockout, observabilidade (access/application/audit log), paginação e filtros, teto de sessões, troca de email, timeouts |
| ✅ | 8 | Escopo de override, cascata de deleção e reativação de usuário (por signup ou por admin, sempre confirmada pelo dono) |

**Ciclo 2 — Domínio pet shop** 🔄 *em andamento* (a numeração das fases continua global)

| | Fase | Entrega |
|---|---|---|
| ✅ | 9 | Pets ligados a Customers (CRUD, escopos *own*/*others*, falecimento ≠ exclusão) e catálogo completo: produto/variante, marca, categoria em árvore, tag, vitrine pública com view por feature efetiva, busca textual com tolerância a erro de digitação e upload de imagem — sem checkout |
| ✅ | 10 | Desbloqueio do front web e dívida de deploy: janela de graça no refresh, `code`s estáveis de login, redes e domínio, seed fail-open por classe de dado |
| ✅ | 11 | O repositório vira o monorepo `pet-oasis`: `apps/api` + `apps/web` + o contrato compartilhado `@pet-oasis/api-contracts`, pnpm workspaces, Turborepo, Conventional Commits e CI |
| 🔄 | 12 | Espinha de autenticação do web (fase do `apps/web`) |
| 🔜 | 13 | Carrinho, pedido e pagamento — o que dá sentido pleno ao soft delete já existente (histórico de venda íntegro) |

Detalhe atômico de cada item em [`docs/todo.md`](../../docs/todo.md).

---

## Documentação do projeto

Esta é a documentação **da API**. O que vale para o sistema inteiro — o mapa do monorepo, os
comandos da raiz, o Turborepo, a convenção de commit, o CI e o fluxo de branches — está no
[README do monorepo](../../README.md) e no [`CLAUDE.md`](../../CLAUDE.md) da raiz; as decisões
de sistema, no [índice de ADRs da raiz](../../docs/adr/README.md).

| Arquivo | Conteúdo |
|---|---|
| [`docs/README.md`](docs/README.md) | **O mapa**: o que é cada pasta de documentação e o caminho de uma ideia até o código |
| [`docs/adr/README.md`](docs/adr/README.md) | Índice do *porquê* de cada decisão — uma linha por decisão, por tema, apontando o ADR |
| [`docs/adr/`](docs/adr/) | Architecture Decision Records: as escolhas estruturais (`0001`–`0010`) e uma decisão por arquivo daí em diante |
| [`docs/todo.md`](../../docs/todo.md) | Roadmap por fase (na raiz do monorepo), com o tracker no GitHub Issues ([`issue-tracker.md`](../../docs/agents/issue-tracker.md)) |
| [`docs/reference/`](docs/reference/) | Consulta pontual: [rotas](docs/reference/endpoints.md), [política de log](docs/reference/logging-policy.md), [backlog](../../docs/reference/backlog.md) |
| [`docs/guides/`](docs/guides/) | Como fazer: [ambiente de dev](docs/guides/dev.md), [deploy da API](docs/guides/deploy.md), [documentar endpoint](docs/guides/documenting-endpoints.md) |
| [`CLAUDE.md`](CLAUDE.md) | Convenções do projeto, escritas para orientar assistência de IA |

---

## Licença

MIT — veja [LICENSE](LICENSE).

---

<div align="center">

Feito com cuidado por **Rafael Maia da Fonseca**

[![GitHub](https://img.shields.io/badge/GitHub-rafaelmaia23-181717?logo=github&logoColor=white)](https://github.com/rafaelmaia23)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-conectar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rafaelmaiadafonseca)

</div>
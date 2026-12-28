# Issue tracker: GitHub

Specs e issues deste repo vivem no **GitHub Issues** de `rafaelmaia23/pet-oasis` — um tracker só,
para API, contratos e web. Use a CLI `gh` para todas as operações; dentro do clone ela infere o
repo pelo `git remote`.

| Onde | O que guarda |
| --- | --- |
| Issue de spec | O desenho negociado de um esforço: problema, solução, decisões, escopo de fora. |
| Sub-issues da spec | Uma fatia cada. É o trabalho propriamente dito. |
| [`docs/todo.md`](../todo.md) | O **índice** das fases: estado, link para a spec aberta, resumo destilado das fechadas. |
| [`docs/reference/backlog.md`](../reference/backlog.md) | O que foi levantado e **conscientemente adiado** — sem fase, sem data. |

`.scratch/` é o **arquivo histórico** do tracker antigo (`.scratch/fase-10-frontline/`,
`.scratch/fase-11-monorepo/` e `.scratch/fase-12-module-depth/`). Não se cria nada novo lá.

## Operações

- **Criar**: `gh issue create --title "..." --body-file <arquivo>` (ou heredoc em `--body`).
- **Ler**: `gh issue view <n> --json number,title,body,labels,comments,parent,blockedBy`.
- **Listar**: `gh issue list --state open --json number,title,body,labels,comments`, com
  `--label` e `--state` conforme o caso.
- **Sub-issue**: `gh issue create --parent <spec> ...`, ou `gh issue edit <spec> --add-sub-issue <n>`.
- **Bloqueio**: dependência nativa do GitHub — `gh issue create --blocked-by <n>,<n> ...` ou
  `gh issue edit <n> --add-blocked-by <m>`. Uma issue está livre quando todo bloqueador fechou.
- **Comentar**: `gh issue comment <n> --body "..."`.
- **Labels**: `gh issue edit <n> --add-label "..."` / `--remove-label "..."`.
- **Fechar**: comente a explicação e depois `gh issue close <n>`.

Issues e PRs dividem a numeração: um `#42` solto pode ser qualquer um dos dois.

## Pull requests como superfície de triagem

**PRs as a request surface: no.** _(`/triage` lê esta flag.)_

## A forma de um esforço

A issue de spec leva o número global da fase no título (`Fase <n> — …`). Cada esforço tem uma
branch `fase-<n>-<slug>`, a partir da `dev`. Trabalho que não é de nenhuma fase tem três
destinos:

- correção pontual ou ajuste de processo → branch solta a partir da `dev` (`fix/<slug>`,
  `docs/<slug>`), sem issue obrigatória;
- ideia sem fase → [`docs/reference/backlog.md`](../reference/backlog.md);
- pendência descoberta no meio de um esforço → sub-issue nova na spec do esforço aberto.

O porquê está em [`docs/adr/0002`](../adr/0002-tracker-folders-are-phases.md).

## A forma de uma issue

Uma **fatia vertical**: atravessa schema, API e teste, é verificável sozinha, e cabe num contexto
fresco. O corpo traz **What to build** (o comportamento ponta a ponta, do ponto de vista de quem
usa) e os critérios de aceite em checklist. Sem caminho de arquivo e sem trecho de código, salvo
quando o trecho codifica uma decisão com mais precisão que a prosa. A exceção à fatia vertical é
o **refactor largo**, sequenciado como expand–contract em issues próprias.

## Branches

- Branch de issue: `feat/fase-<n>-<issue>-<slug>` (ex.: `feat/fase-12-10-api-client`), a partir
  da branch do esforço, com o número da issue no GitHub.
- Volta para a branch do esforço por merge `--no-ff`.

## Fechar uma issue

Marque os critérios de aceite, comente o que de fato ficou pronto e feche **depois do merge na
branch do esforço**. `Closes #<n>` não serve aqui: o GitHub só fecha sozinho no merge para a
branch padrão. Item que veio do backlog também é marcado lá.

## Fechar um esforço

1. Cada decisão nomeada na spec ganha dono permanente — um **ADR** (no app dono, ou em
   `docs/adr/` da raiz quando é de sistema) e a linha no índice. **Migrar antes de fechar.**
2. A issue de spec ganha o comentário `fechada em <AAAA-MM-DD> — porquê promovido a <caminhos>`
   e é fechada. Confira que os caminhos existem: o `pnpm docs:check` não lê o GitHub.
3. O esforço encolhe no [`docs/todo.md`](../todo.md) para um bloco de resultado
   ([`docs/guides/todo-phases.md`](../guides/todo-phases.md)). A fase ganha ✅ quando o último
   esforço dela fecha.

## A regra que mais quebra: pendência vai para a frente, nunca para trás

Uma pendência para uma etapa **futura** vira **uma issue nova** — nunca um comentário na issue
recém-fechada.

## Quando uma skill disser "publicar no issue tracker"

Crie uma issue no GitHub. Item que não pertence a nenhum esforço planejado vai para
`docs/reference/backlog.md`, com o problema que resolve e o tamanho estimado (**P** = uma issue ·
**M** = uma feat-branch · **G** = fase própria).

## Quando uma skill disser "buscar o ticket relevante"

`gh issue view <n> --comments`. Para o *porquê*, siga para a spec (a issue mãe), para o índice de
ADRs do app (`apps/api/docs/adr/README.md`) ou para o ADR citado — ver
[`domain.md`](domain.md).

## Operações de wayfinding

Usadas pelo `/wayfinder`. O **mapa** é uma issue, com uma sub-issue por ticket.

- **Mapa**: issue com a label `wayfinder:map`, com o corpo Notas / Decisões-até-agora / Névoa.
- **Filho**: sub-issue do mapa, com a label `wayfinder:<tipo>` (`research`/`prototype`/
  `grilling`/`task`). Crie as labels `wayfinder:*` no primeiro uso.
- **Bloqueio**: dependência nativa, como acima.
- **Fronteira**: sub-issues abertas do mapa, sem responsável e sem bloqueador aberto; vence a
  primeira na ordem do mapa.
- **Reclamar**: `gh issue edit <n> --add-assignee @me`, antes de qualquer trabalho.
- **Resolver**: comente a resposta, feche a issue e acrescente um ponteiro em Decisões-até-agora.

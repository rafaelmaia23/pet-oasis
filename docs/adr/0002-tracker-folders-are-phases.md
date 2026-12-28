# O tracker é o GitHub Issues: cada esforço é uma issue de spec com sub-issues

> Decisão de sistema. **Primeira versão em 2026-09-21** (issue 15 de
> `.scratch/fase-11-monorepo/issues/15-scratch-folders-are-phases.md`): tracker em markdown,
> pasta = fase. **Reescrita em 2026-09-23**: pasta = **esforço**, e uma fase tem de um a n
> esforços. **Reescrita em 2026-12-28**: o tracker saiu do repo para o GitHub Issues. O nome
> deste arquivo é o da primeira versão; o slug não é contrato.

**Decidimos** usar o GitHub Issues do próprio repo. O markdown em `.scratch/` versionava o
estado do trabalho junto com o código: abrir, bloquear ou fechar uma issue pedia commit e
obedecia ao fluxo de branches. O GitHub dá estado, sub-issues, dependências e labels nativos,
lidos pelo `gh`, e é o alvo padrão das skills.

- **Fase** continua capítulo do roadmap: um número global, um título, uma entrada em
  `docs/todo.md`. Não é branch nem PR; ganha ✅ quando o último esforço fecha.
- **Esforço** continua a unidade de trabalho e de entrega: uma issue de spec (com o número da
  fase no título), uma sub-issue por fatia, uma branch `fase-<n>-<slug>`, um PR para a `dev` e
  um fecho próprio.
- A branch de issue é `feat/fase-<n>-<issue>-<slug>`. O número do GitHub é único no repo, então
  a branch não precisa mais carregar o nome do esforço, como precisava quando a numeração era
  local e reiniciava em `01`.
- Trabalho que não é de nenhuma fase é branch solta a partir da `dev`, entrada em
  `docs/reference/backlog.md`, ou sub-issue num esforço aberto.

**`.scratch/` vira arquivo histórico** (Fases 10 e 11 e o esforço `fase-12-module-depth`, todos
fechados) e não é migrado: é muito citado por ADRs e comentários, e trabalho fechado não ganha
nada com estado vivo. O esforço aberto `fase-12-web-auth-spine` foi migrado inteiro (spec #6,
sub-issues #7–#18) e a pasta dele saiu do repo, para não haver duas fontes. O `docs:check`
continua provando a forma das pastas do arquivo e os caminhos citados.

**O que se perde:** o `docs:check` exigia que a spec fechada nomeasse ADRs existentes, e ele não
lê o GitHub. Para os esforços novos, "migrar antes de fechar" é conferido à mão no fecho, pelo
comentário `fechada em <data> — porquê promovido a <caminhos>`.

**A reversão anterior, que continua valendo.** Com pasta = fase = branch, mudar a ordem de
execução exigia renumerar, porque o termo *fase* acumulava capítulo do roadmap, unidade de
entrega e pasta do tracker. Separar **esforço** de **fase** resolveu isso, e a separação
atravessa a mudança de tracker. "Esforço" é termo de processo, não de domínio, e não entra em
glossário nenhum (`docs/adr/0001-domain-docs-follow-the-skill.md`).

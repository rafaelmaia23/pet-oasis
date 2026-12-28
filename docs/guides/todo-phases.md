# As duas formas de uma fase no `todo.md`

O [`todo.md`](../todo.md) é o **índice** das fases, não o caderno de trabalho — o caderno é a
issue de spec de cada **esforço** no GitHub, com as sub-issues dela (uma fase tem um esforço ou
mais; ver [`../agents/issue-tracker.md`](../agents/issue-tracker.md)). Cada fase aparece no índice de **uma de duas formas**, e qual delas depende só de a
fase estar aberta ou fechada — e ela está aberta enquanto sobrar esforço dela sem fechar.

## Fase aberta — enquanto está em execução

Poucas linhas, e um ponteiro. Nada de passo-a-passo, nada de pendência solta: isso tudo vive
nas issues.

```markdown
## 🔄 Fase <n> — <título>
> O recorte da fase em uma ou duas linhas, e um **ponteiro por esforço**:
> o link da issue de spec, de onde saem as sub-issues daquele esforço.
- 🔄 `fase-<n>-<slug>`: o recorte do esforço em uma linha. Spec #<s>; <k> de <total> issues.
- ⬜ `fase-<n>-<outro-slug>`: idem, para o esforço que ainda não começou (a spec nasce com o
  planejamento dele).
```

Por que tão pouco: enquanto a fase corre, a spec e as issues são a fonte da verdade sobre o
que foi decidido e o que falta. Repetir aqui produz duas versões da mesma decisão envelhecendo
em ritmos diferentes — que foi exatamente o que aconteceu na Fase 9.

## Fase encolhida — assim que ela fecha

É a memória de resultado, e é **permanente**. Numa fase com mais de um esforço, **um bloco por
esforço**, cada um escrito no fecho do seu. O molde, praticado nas Fases 7, 8 e 9:

```markdown
## Fase <n> — <título> ✅
> Uma nota de abertura: o que a fase entregou, em quantas issues, e **os ponteiros** para
> onde o porquê mora agora (os ADRs).
- Um bullet por **grupo de issues**, dizendo o que ficou decidido e por quê — não o que
  foi planejado.
- …
- Fechos: o que o fecho corrigiu, e a suíte + `typecheck` + `lint` + `docs:check` verdes.
```

Ordem de grandeza: uma fase de 14 issues cabe em ~10 bullets. O detalhe de execução continua
recuperável — nas issues fechadas, que não são apagadas, e no histórico do git.

## As três regras da transição

1. **Encolher é trabalho de fecho do próprio esforço**, não do esforço seguinte nem da fase
   seguinte.
2. **Migrar antes de fechar.** Cada decisão nomeada na spec precisa ter dono em
   um ADR (do app, ou da raiz quando é de sistema) **antes** de a fase fechar. Decisão sem dono não fecha:
   escrever o dono é o trabalho. Na prática, isso quer dizer montar uma tabela de rastreio
   (decisão → arquivo de destino) e conferi-la.
3. **A spec é marcada e fechada, não apagada.** No fecho, a issue de spec ganha o comentário
   `fechada em <AAAA-MM-DD> — porquê promovido a <caminhos>` e é fechada. O `pnpm docs:check`
   não lê o GitHub: conferir que os caminhos existem é parte do fecho. É o marcador que
   sustenta a regra 2.

## Numeração

A numeração de fase é **global e nunca reinicia** — os "ciclos" agrupam a leitura, não a
contagem. O número da issue é o do GitHub. A branch do esforço é `fase-<n>-<slug>`
(`fase-12-web-auth-spine`) e a de issue é `feat/fase-<n>-<issue>-<slug>`. O porquê da forma
está em [`../adr/0002`](../adr/0002-tracker-folders-are-phases.md).

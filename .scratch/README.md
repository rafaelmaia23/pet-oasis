# `.scratch/` — arquivo histórico do tracker

**Trabalho novo não entra aqui.** O tracker em uso é o **GitHub Issues** de
`rafaelmaia23/pet-oasis` ([`docs/agents/issue-tracker.md`](../docs/agents/issue-tracker.md)). O
porquê da mudança está em [`docs/adr/0002`](../docs/adr/0002-tracker-folders-are-phases.md).

Esta pasta guarda os esforços que nasceram e **fecharam** no tracker antigo, em markdown:

```
.scratch/
├── fase-10-frontline/        ← uma pasta por esforço: `fase-<n>-<slug>/`
│   ├── spec.md               ← o desenho negociado
│   └── issues/               ← uma issue por arquivo, numerada a partir de `01`
├── fase-11-monorepo/
└── fase-12-module-depth/     ← o primeiro esforço da Fase 12
```

O segundo esforço da Fase 12, `fase-12-web-auth-spine`, foi migrado para o GitHub: a spec é a
issue [#6](https://github.com/rafaelmaia23/pet-oasis/issues/6), e as sub-issues #7–#18 são os
antigos arquivos `00`–`11`, na mesma ordem.

## O que continua valendo

**Tudo aqui é citável.** Os arquivos têm endereço estável, e ADRs e comentários de `src/` os
citam. O `pnpm docs:check` prova que o caminho citado existe, que cada pasta segue o padrão
`fase-<n>-<slug>/` com `spec.md`, e que spec marcada como fechada nomeia destinos que existem.

**É retrato, não fonte.** Uma spec registra uma negociação num instante. Quem quer o *porquê*
vigente lê o ADR. Os nomes de arquivo citados aqui dentro são os da época (o glossário, hoje
`GLOSSARY.md`, chamava-se `CONTEXT.md`).

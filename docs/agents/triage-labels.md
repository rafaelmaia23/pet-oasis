# Triage Labels

As skills falam em cinco papéis canônicos de triagem. Cada um é uma **label do GitHub** com o
mesmo nome.

| Papel nas skills | Label no GitHub | Significado |
| --- | --- | --- |
| `needs-triage` | `needs-triage` | Precisa ser avaliado antes de virar trabalho |
| `needs-info` | `needs-info` | Esperando informação de quem reportou |
| `ready-for-agent` | `ready-for-agent` | Totalmente especificado, pronto para um agente rodar sozinho |
| `ready-for-human` | `ready-for-human` | Exige implementação humana (ou decisão de negócio pendente) |
| `wontfix` | `wontfix` | Não será feito |

Aplique com `gh issue edit <n> --add-label <label>`; uma issue carrega um papel por vez. Issue
aberta sem nenhuma delas conta como `needs-triage`: o default é "ainda não avaliado", nunca
"pronto para rodar". A issue de spec pai não leva label de triagem.

## Onde a triagem para

Um item que dependa de **regra de negócio, design de domínio ou trade-off de produto** nunca é
`ready-for-agent`: é `ready-for-human`, mesmo que a implementação seja trivial. Essa é a regra
crítica do `CLAUDE.md` — o agente não decide regra de negócio sozinho.

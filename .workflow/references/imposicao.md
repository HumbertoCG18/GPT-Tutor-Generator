# Imposição: o que faz cumprir cada regra do núcleo

Tabela regra → imposição (#1187, AUDITORIA-53) das frases de `workflow.md` › "Núcleo obrigatório". `Nº` é `N<item>.<frase>`, na ordem do arquivo; `Trecho` é a obrigação, cópia literal da frase (uma frase com várias obrigações ocupa várias linhas). `Imposição` é `hook`, `teste`, `lint`, `CI`, `script` ou `só texto`. `Evidência` é o `caminho` e o `símbolo` que a faz cumprir; em `só texto` fica vazia.

`bin/test_imposicao.py` confere que cada frase tem linha, que a evidência existe e que o caminho é um ponto de entrada daquela imposição. Ele não prova que a evidência é a certa para a frase nem que o corte é fino o bastante: isso é do revisor. Controle que cobre só parte da obrigação (o `pre-commit.py` recusa commit sem Gate 1, não a implementação; `gates.py invalido` aceita de dia uma linha de Gate 2 sem conferir o diff; `literal-key-guard.py` não lê o brief de delegação) não conta: a linha é `só texto`. Sem check proposto para as linhas `só texto` (lista no fim): pela regra de references/learning.md, check novo só entra com um erro real citado.

| Nº | Trecho | Imposição | Evidência |
|---|---|---|---|
| N1.1 | Claude Code é o terminal principal e implementa/testa | só texto | |
| N1.1 | pelo nível definido pelo investigador em references/routing.md | só texto | |
| N1.2 | Codex planeja/orquestra tarefas complexas, revisa, audita, busca código, escreve documentação/pesquisa e implementa T1/T2 quando a cota do Claude aperta | só texto | |
| N1.3 | Antigravity (AGY) entra só por escolha explícita | só texto | |
| N1.4 | Uma tarefa tem um coordenador | script | `bin/coordenacao.py` `tomar` |
| N1.4 | cada arquivo um escritor | só texto | |
| N1.4 | papéis não autorizam trocar modelo silenciosamente | só texto | |
| N2.1 | Tarefa pequena fica no executor atual | só texto | |
| N2.2 | Decomposição complexa pode ir ao Codex | só texto | |
| N2.2 | com brief delimitado | hook | `hooks/delegate-gate.py` `check` |
| N2.2 | planejamento não consome nem substitui a revisão independente | só texto | |
| N2.3 | Não abrir chamada apenas para ocupar as três assinaturas | só texto | |
| N3.1 | Gate 1: plano aprovado antes de implementação nova | só texto | |
| N3.2 | Gate 2: diff confirmado antes de commit | só texto | |
| N3.2 | à noite, em T1/T2 fora das guardas ou em guarda que o dono liberou no Gate 1 (`gate1-aprovado --guarda`, #1037), o Gate 2 é automático (`noite-auto`, references/noite.md) | script | `bin/gates.py` `noite_auto` |
| N3.3 | Gate 3: merge na `dev`, sempre do dono | só texto | |
| N3.3 | nunca à noite | hook | `hooks/git-lock.py` `night_merge_reason` |
| N3.3 | a noite só mergeia em `dev-noite` | script | `bin/gates.py` `verificar_pr_noite` |
| N3.3 | a promoção `dev-noite` → `dev` é um Gate 3 de manhã (references/noite.md, "Merge da noite e promoção") | só texto | |
| N3.4 | Autorização já dada no escopo persiste | só texto | |
| N3.4 | continuar não autoriza commit, merge/deploy nem outra revisão | só texto | |
| N3.5 | Formato dos cards: references/delivery.md:21-58 | hook | `plugins/gate2-pergunta/hooks/register.tsx` `register` |
| N4.1 | Grilling (T2/T3, antes do plano): todas as perguntas abertas numa única rodada pela ferramenta de escolha nativa (no Claude Code, `AskUserQuestion`: até 4 por chamada, a resposta sugerida em 1º com "(Recomendado)") | só texto | |
| N4.1 | sem ela, numa única mensagem, cada uma com resposta sugerida | só texto | |
| N4.2 | O plano só sai depois das respostas | só texto | |
| N4.3 | T0/T1 não passam por isso | só texto | |
| N5.1 | Revisão do plano (T2/T3, de dia, antes do Gate 1 | só texto | |
| N5.1 | #984): uma rodada Codex sobre o texto do plano (`astra_review.py plano-run --tarefa ID --worktree W --plano ARQUIVO`) | só texto | |
| N5.1 | e o veredito vai na linha `Revisão:` do cartão do Gate 1 | script | `bin/gates.py` `fatos1` |
| N5.2 | NOT APPROVED: corrigir o plano e rodar a próxima | só texto | |
| N5.2 | as rodadas seguem sozinhas até o teto do nível (4 em T1/T2 | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_by_day_a_t2_plan_runs_four_rounds_alone_and_a_fifth_needs_new_words` |
| N5.2 | 6 em T3 | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_by_day_a_t3_plan_runs_two_codex_then_claude_up_to_six` |
| N5.2 | #1058), e o Gate 1 só chega ao dono com a última rodada APPROVED ou no teto, com os achados | só texto | |
| N5.3 | Além do teto, só com as palavras do dono para aquela rodada | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_by_day_a_t2_plan_runs_four_rounds_alone_and_a_fifth_needs_new_words` |
| N5.4 | O veredito informa e não aprova: de dia o Gate 1 é sempre do dono | só texto | |
| N5.5 | À noite vale references/noite.md (só T1/T2) | só texto | |
| N5.6 | Detalhe em references/review.md | só texto | |
| N6.1 | Medição de planos (T2/T3): cada versão do plano apresentada ao Gate 1 conta | só texto | |
| N6.1 | cada versão reprovada (dono nega ou pede novo plano) vira uma linha em `.workflow/local/gates.jsonl` do checkout principal (`python bin/gates.py gate1-reprovado --tarefa ID --motivo "…" [--grilling]`) | script | `bin/gates.py` `main` |
| N6.2 | O Gate 2 do dono também: `bin/gates.py gate2 --tarefa ID --aprovador dono --citacao "texto literal" [--issue N --pr N]` | script | `bin/gates.py` `main` |
| N6.3 | O Gate 2 de merge é gravado a partir do cartão (`gates.py cartao --pr N`), depois do push: `gate2 --pr N --sha X` | só texto | |
| N6.3 | linha gravada antes do commit prende o head velho e `verificar --pr` a recusa | teste | `bin/test_gates.py` `test_verificar_pr_sha` |
| N6.4 | Retenção: até a campanha EFICIENCIA fechar | só texto | |
| N6.5 | Métrica: reprovadas ÷ apresentadas, antes e depois da regra | só texto | |
| N6.6 | Sem baseline medido ainda | só texto | |
| N7.1 | Código relevante recebe revisão read-only do revisor, sem recursão/retry | só texto | |
| N7.1 | rodadas automáticas até o teto do nível (4 em T1/T2 | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_by_day_t1_t2_rounds_two_to_four_run_alone_and_the_fifth_is_the_owners` |
| N7.1 | 6 em T3 | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_by_day_t3_runs_six_rounds_alone_and_the_seventh_needs_words` |
| N7.1 | em references/review.md | só texto | |
| N7.1 | o executor selecionado corrige | só texto | |
| N7.2 | Registrar a tentativa antes da chamada | hook | `hooks/delegate-gate.py` `check` |
| N7.2 | falha | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_failure_and_quota_consume_the_attempt_and_remove_the_marker` |
| N7.2 | timeout | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_timeout_consumes_the_attempt_and_removes_the_marker` |
| N7.2 | quota também a consomem | teste | `plugins/astra-review/scripts/test_astra_review.py` `test_failure_and_quota_consume_the_attempt_and_remove_the_marker` |
| N7.3 | Documentação simples recebe conferência local | só texto | |
| N8.1 | Persistir tarefa/escopo | só texto | |
| N8.1 | branch | hook | `hooks/delegate-gate.py` `check` |
| N8.1 | HEAD | só texto | |
| N8.1 | Gates | só texto | |
| N8.1 | contador e chamada | só texto | |
| N8.1 | em .workflow/local/active-task.md (legado: .workflow-local/) antes de delegar | hook | `hooks/delegate-gate.py` `check` |
| N8.2 | Só o coordenador atualiza esse estado | só texto | |
| N8.2 | tracker/handoff guarda resultados e pendências | só texto | |
| N8.3 | Não reabrir tarefa concluída | teste | `hooks/test_sincroniza_tarefa.py` `test_never_reopens_a_concluded_task` |
| N8.3 | nem zerar contador | só texto | |
| N9.1 | Vínculos (repositório, ID da tarefa da campanha, issue, PR, `task` e rodada do Astra): gravar nos momentos de references/campaigns-details.md › Vínculos | só texto | |
| N9.2 | O `task` do Astra é o número da issue, não o ID da tarefa | só texto | |
| N10.1 | Quota esgotada: salvar estado e aguardar orientação | só texto | |
| N10.1 | sem troca silenciosa de provider | só texto | |
| N10.1 | a reserva de routing.md › Camadas é registrada no estado | script | `bin/coordenacao.py` `tomar` |
| N10.2 | Gate técnico indisponível deve ser declarado | só texto | |
| N10.3 | Arquivo presente, configuração concluída e execução observada são provas distintas | só texto | |
| N10.3 | check não rodado fica "não executado", nunca aprovado | só texto | |
| N11.1 | Issue antes de mudança | só texto | |
| N11.1 | branch por escopo | só texto | |
| N11.1 | PR relacionado | script | `bin/gates.py` `verificar_pr` |
| N11.1 | verificações proporcionais | script | `bin/selecionar_testes.py` `select` |
| N11.2 | Preservar alterações de outras sessões | só texto | |
| N11.3 | Conferir artefato/testes, nunca concluir só pelo exit code | só texto | |
| N12.1 | Ler apenas fontes da tarefa/fase | só texto | |
| N12.1 | não repetir conteúdo inalterado | só texto | |
| N12.2 | Resultados pequenos podem ser agrupados | só texto | |
| N12.2 | documento grande fica isolado e, se necessário, em blocos consecutivos até EOF | só texto | |
| N12.3 | Meta de saída por ferramenta: 2.000 tokens, com exceção explícita quando necessária | só texto | |
| N13.1 | Não embutir segredos, históricos completos ou catálogos no brief | só texto | |
| N13.2 | Logs completos ficam locais | só texto | |
| N13.2 | retornar resultado/evidência decisiva | só texto | |

## Só texto

N1.1 Claude Code é o terminal principal e implementa/testa
N1.1 pelo nível definido pelo investigador em references/routing.md
N1.2 Codex planeja/orquestra tarefas complexas, revisa, audita, busca código, escreve documentação/pesquisa e implementa T1/T2 quando a cota do Claude aperta
N1.3 Antigravity (AGY) entra só por escolha explícita
N1.4 cada arquivo um escritor
N1.4 papéis não autorizam trocar modelo silenciosamente
N2.1 Tarefa pequena fica no executor atual
N2.2 Decomposição complexa pode ir ao Codex
N2.2 planejamento não consome nem substitui a revisão independente
N2.3 Não abrir chamada apenas para ocupar as três assinaturas
N3.1 Gate 1: plano aprovado antes de implementação nova
N3.2 Gate 2: diff confirmado antes de commit
N3.3 Gate 3: merge na `dev`, sempre do dono
N3.3 a promoção `dev-noite` → `dev` é um Gate 3 de manhã (references/noite.md, "Merge da noite e promoção")
N3.4 Autorização já dada no escopo persiste
N3.4 continuar não autoriza commit, merge/deploy nem outra revisão
N4.1 Grilling (T2/T3, antes do plano): todas as perguntas abertas numa única rodada pela ferramenta de escolha nativa (no Claude Code, `AskUserQuestion`: até 4 por chamada, a resposta sugerida em 1º com "(Recomendado)")
N4.1 sem ela, numa única mensagem, cada uma com resposta sugerida
N4.2 O plano só sai depois das respostas
N4.3 T0/T1 não passam por isso
N5.1 Revisão do plano (T2/T3, de dia, antes do Gate 1
N5.1 #984): uma rodada Codex sobre o texto do plano (`astra_review.py plano-run --tarefa ID --worktree W --plano ARQUIVO`)
N5.2 NOT APPROVED: corrigir o plano e rodar a próxima
N5.2 #1058), e o Gate 1 só chega ao dono com a última rodada APPROVED ou no teto, com os achados
N5.4 O veredito informa e não aprova: de dia o Gate 1 é sempre do dono
N5.5 À noite vale references/noite.md (só T1/T2)
N5.6 Detalhe em references/review.md
N6.1 Medição de planos (T2/T3): cada versão do plano apresentada ao Gate 1 conta
N6.3 O Gate 2 de merge é gravado a partir do cartão (`gates.py cartao --pr N`), depois do push: `gate2 --pr N --sha X`
N6.4 Retenção: até a campanha EFICIENCIA fechar
N6.5 Métrica: reprovadas ÷ apresentadas, antes e depois da regra
N6.6 Sem baseline medido ainda
N7.1 Código relevante recebe revisão read-only do revisor, sem recursão/retry
N7.1 em references/review.md
N7.1 o executor selecionado corrige
N7.3 Documentação simples recebe conferência local
N8.1 Persistir tarefa/escopo
N8.1 HEAD
N8.1 Gates
N8.1 contador e chamada
N8.2 Só o coordenador atualiza esse estado
N8.2 tracker/handoff guarda resultados e pendências
N8.3 nem zerar contador
N9.1 Vínculos (repositório, ID da tarefa da campanha, issue, PR, `task` e rodada do Astra): gravar nos momentos de references/campaigns-details.md › Vínculos
N9.2 O `task` do Astra é o número da issue, não o ID da tarefa
N10.1 Quota esgotada: salvar estado e aguardar orientação
N10.1 sem troca silenciosa de provider
N10.2 Gate técnico indisponível deve ser declarado
N10.3 Arquivo presente, configuração concluída e execução observada são provas distintas
N10.3 check não rodado fica "não executado", nunca aprovado
N11.1 Issue antes de mudança
N11.1 branch por escopo
N11.2 Preservar alterações de outras sessões
N11.3 Conferir artefato/testes, nunca concluir só pelo exit code
N12.1 Ler apenas fontes da tarefa/fase
N12.1 não repetir conteúdo inalterado
N12.2 Resultados pequenos podem ser agrupados
N12.2 documento grande fica isolado e, se necessário, em blocos consecutivos até EOF
N12.3 Meta de saída por ferramenta: 2.000 tokens, com exceção explícita quando necessária
N13.1 Não embutir segredos, históricos completos ou catálogos no brief
N13.2 Logs completos ficam locais
N13.2 retornar resultado/evidência decisiva

# Fila de campanhas

Ler ao consultar, selecionar, reservar ou atualizar campanhas; não carregar preventivamente.
Antes de pegar uma tarefa com issue, conferir o rótulo `duet`/`local` (references/parallel.md › Duet e sessão local).
Política canônica; o estado vive em `.workflow/campanhas.json` do checkout principal do projeto
(o mesmo arquivo em qualquer worktree). Não há daemon nem garantia técnica de obediência: a disciplina é do coordenador.

## Registro

- Ferramenta: `bin/campanhas.py` — `listar [--noite] [--rodada] [--curto] [--arquivo] [--json]`, `arquivar [--dias N]`, `validar`, `estado ID NOVO [--evidencia T] [--resultado T]`, `tarefa`, `titulo ID|ACH-NNNN "texto"` (corrige título gravado; o título que o Git Bash converteu em `C:/Program Files/Git/...` volta a começar com `/` em toda gravação, ESTABILIZA-40), `campanha ID "título" [--prioridade N] [--janela J] [--nota T]`, `janela`, `foco [ID …] [--limpar]`, `nivel ID T0..T3`, `depende ID [--mais ID …] [--menos ID …]`, `prioridade`, `passo`, `ativa [--todas]`, `noite`, `rodada`, `noite-flag`, `achado`, `achados`, `pedido`, `triar`, `limpar-achados`, `vincular`, `vinculos-propor`, `sobreposicao`, `selecionar [--limite N] [--dry-run]`, `paralelo [--dry-run | --conferir A B]`. `--registro CAMINHO` substitui o local. O hook SessionStart (hooks/README.md) injeta `listar --curto`.
- Movido para [campaigns-details.md › Registro: caminhos raros](campaigns-details.md#registro-caminhos-raros): arquivo (`arquivar`), diário da noite, vetos (`vetos.json`) e gabarito do painel do Alethe.
- Campanha: `id`, `titulo`, `prioridade`, `janela`, `depende_de`, `worktrees`, `handoff`, `atualizado_em`, `decomposta`, `tarefas`.
- Tarefa, campo opcional `worktree` (texto, pasta da worktree): `campanhas.py estado <id> <novo> --worktree <pasta>`; `validar` exige texto. `manutencao.py` lista em `tarefas_concluidas` a worktree cuja tarefa está `concluída`, candidata a retirar (o estado do git continua decidindo).
- Tarefa, campo opcional `gate_2` (`pendente` ou `aprovado`): `campanhas.py estado <id> <novo> --gate2 pendente|aprovado`; `validar` recusa outro valor. `pendente` = trabalho pronto aguardando o Gate 2 do dono; `aprovado` só depois da aprovação dele.
- Campanha, campo opcional `foco` (PARALELO-22, #1080): só vale `true`, outro valor é recusado por `validar` (`<ID>: foco inválido …`); sem o campo está fora de foco. Comando: `campanhas.py foco ID …` troca o conjunto inteiro (grava `foco: true` nas dadas e tira das demais, sem mexer em `atualizado_em`), `foco` lista, `foco --limpar` tira de todas; ID que não é campanha sai com 1 sem gravar. Só o painel lê: a seção `Campanhas em foco` mostra uma linha por campanha (`ID N/M pct%  ▶ <1ª tarefa pronta sem espera>`; a campanha em foco que concluiu sai do `listar --curto` e o painel a lê do registro: `ID concluída`); nenhum gate nem seleção usa `foco`.
- Tarefa, campo opcional `prioridade` (PRIORIDADE-01, #971; texto, não confundir com o número da campanha): `alta` ou `baixa`; sem o campo vale `normal`, e `normal` escrito é recusado por `validar`, como qualquer outro valor ou tipo. `prioridade_da(t)` devolve `alta`, `normal` ou `baixa`. Comando: `campanhas.py prioridade ID alta|normal|baixa` grava `alta`/`baixa` ou remove o campo (`normal`, sem erro se já não existe); sai com 1 e não grava se a tarefa não existe, está concluída/descartada ou a noite está ligada (mesma recusa do `janela`, #597). Na criação: `tarefa … --prioridade alta|baixa`. Lida por (PRIORIDADE-02, #974) `tomar`, `selecionar`, `listar --noite`, `listar --rodada`, `listar` (bloco final `Prioridade alta:`), `listar --curto` (linha `Prioridade alta: ID, ID, ID (+N)`, só com tarefa alta aberta) e o painel: prioridade efetiva = a maior entre a da tarefa e a das tarefas abertas que esperam por ela (`depende_de` da tarefa ou da campanha cita o id dela ou o da campanha dela), em cadeia, e a saída diz `de <ID>`; tarefa final não transmite. Ordem da fila: prioridade efetiva (alta, normal, baixa), depois a da campanha, depois o registro; só ordena, quem vai à noite segue `elegivel_efetivo`.
- Tarefa, campo opcional `medicao` (#1017; medição longa sem ninguém olhando): só vale `true`, outro valor ou tipo é recusado por `validar` (`<ID>: medicao inválida …`); sem o campo não é medição. Comando: `campanhas.py medicao ID sim|nao` grava `medicao: true` ou remove o campo; sai com 1 e não grava se a tarefa não existe, está concluída/descartada ou a noite está ligada. Regra: só à noite (`tomar`, `selecionar`, `listar --noite`, `--rodada`), abaixo da prioridade efetiva: dentro da mesma prioridade a tarefa marcada vem antes (`fila(..., noite=True)`); `alta` sem a marca segue antes de `normal` com ela; `listar` de dia e `altas` mantêm a ordem de antes.
- Pedidos do dono (PRIORIDADE-03, #975): `.workflow/pedidos.json` ao lado do registro, lista na ordem de prioridade do dono (`id` `PED-NNN`, `data`, `texto`, `alvos` de campanha ou tarefa, `estado` `aberto`/`fechado`). Comando: `campanhas.py pedido novo "texto" --alvo ID [ID …] [--data AAAA-MM-DD]`, `listar [--todos]`, `ordem ID N`, `fechar ID`; os que gravam saem com 1 sem gravar com a noite ligada. O estado é medido na hora, nunca gravado: `alvo inexistente`, `feito` (alvos finais ou arquivados), `parado há N dias` (N >= 3 desde o `atualizado_em` mais recente das campanhas dos alvos abertos), `andando` ou `sem data` (nenhuma campanha dos alvos abertos com `atualizado_em` legível; não vira aviso). Abertura (`listar --curto`): `Pedido parado: PED-001 há 4 dias (ELEGE) (+N)`, só com pedido parado. Entra no lote do `registro_sync.py` (#979) como o quarto arquivo: formato inválido bloqueia o lote, alvo inexistente só avisa.
- Tarefa: `id`, `titulo`, `nivel`, `estado`, `depende_de`, `janela`, `eixo`, `nota`, `motivo`, `origem`, `evidencia`, `resultado`, `recorrente`, `passos` (`[{texto, feito}]`; o atual é o primeiro não feito).
- Estados: proposta · pronta · em execução · bloqueada · reservada · concluída · descartada (fechada sem entrega: fora do percentual, vale de qualquer estado, inclusive concluída). `estado … concluída` é recusado com passo aberto. Com a noite ligada, `estado … pronta` é recusado: à noite `proposta` vira `pronta` só por `selecionar` (que de dia recusa; issue, vínculo, worktree e `active-task.md` juntos; references/noite.md, #721); de dia o dono promove por `estado`. Janelas: assistida · noite · qualquer. `depende_de` aceita IDs de tarefa ou de campanha; `campanhas.py depende ID [--mais ID …] [--menos ID …]` o edita na tarefa aberta (`--mais` sem repetir; recusa ID inexistente, `--menos` fora da lista, tarefa final, noite ligada, e ciclo, inclusive o que passa pela campanha: esperar uma campanha é esperar as tarefas dela; tarefa irmã sem dependência não é ciclo).
- `paralelo` (PARALELO-05, #1057), só de dia (com a noite ligada recusa, exit 1): abre duas tarefas `pronta` de campanhas diferentes (1ª da fila e 1ª seguinte de outra campanha; sem PR, sem worktree, sem dependência aberta e fora da noite: nem `candidata_noite`), cada uma com issue (reusa a vinculada), worktree em `alw-wt/<N>` a partir de `origin/<tronco>` e `active-task.md` com `paralelo: <ID do par>`. Grava `worktree` e `janela: assistida` na tarefa, que segue `pronta` e nunca vai à fila da noite (`tomar`); a cota da noite não muda. Falha no par deixa a 1ª aberta (`paralelo_estado: aguarda par`, exit 1): o próximo `paralelo` a reusa e confere a parceira de novo. `paralelo --conferir A B` lê o `arquivos_permitidos` das duas como a guarda lê (`gates.plano`) e cruza entre elas e com toda outra worktree (diff contra `origin/<tronco>`, não commitado e `arquivos_permitidos`; só tarefa em `concluída`/`descartada` é ignorada); sem cruzamento grava `paralelo_estado: liberado` e imprime `cd <pasta>; claude`. `paralelo_estado` é só aviso: nenhum hook o lê.
- Mudar estado só por `estado`: grava escrita atômica e atualiza `atualizado_em`. Narrativa longa vai ao arquivo `handoff` da campanha, não ao registro. Rodar `validar` após edição manual.
- Criar tarefa só por `tarefa CAMPANHA "título" --nivel T0..T3 [--estado proposta|pronta] [--depende ID ...] [--origem USER|CODE|DECISION]`: imprime o id novo `<CAMPANHA>-NN` (maior sufixo numérico da campanha + 1, mín. 2 dígitos, nunca reusa; colisão no registro incrementa). A Todo List do Alethe usa a mesma regra, o mesmo lock e a mesma escrita atômica. Criar campanha só por `campanha`.
- Nível obrigatório (#1070): `tarefa` e `triar --virar` sem `--nivel` saem com 1 e não gravam (a retomada de triagem interrompida dispensa). `campanhas.py nivel ID T0..T3` troca o nível só de tarefa `proposta` ou `pronta` sem Gate 1 dado: com `gate1-aprovado` ou `gate1-revisor` (mesmo vencido) recusa, e só o `gate1-reprovado` do dono libera; recusa também noite ligada (#597) e tarefa inexistente. A chave de topo `nivel_obrigatorio` do registro é a trava: `write_atomic` a grava `true` quando nenhuma tarefa aberta está sem nível (zerar por `nivel`, por `estado … descartada`/`concluída` ou por `arquivar` liga) e ela nunca volta a `false`; o `nivel` que a liga avisa. Sem a trava, `validar` avisa (`Aviso: N tarefa(s) aberta(s) sem nível`, exit 0); com ela, cada tarefa aberta sem nível é erro (`<ID>: tarefa aberta sem nível`, exit 1). `validate()` não muda: hooks e escritores não travam. `cmd_reconciliar` de `registro_sync.py` grava o mesclado por `write_atomic`: se a mescla zerar a contagem, a chave entra depois dos hashes do lote e o próximo `publicar` leva só a chave (aceito; sem perda de dado). Limite: se a contagem zerar fora do script (edição à mão, Todo List do Alethe que regrave sem a chave), a trava só liga na próxima escrita do script.
- IDs estáveis, nunca reutilizados; `origem` USER, CODE ou DECISION. Deduplicar por issue/resultado/escopo.
- `decomposta: false` mostra `+?` no total: escopo desconhecido é "a definir", nunca zero.
- Goals referenciam tarefas; não duplicam contagem nem aceite.
- Campanha só fecha com 100% dos aceites cumpridos e integração aprovada, não pela emissão de relatório.

## Elo com a tarefa ativa

Em todo repo o tronco é a `dev`; a `main` é backup e só recebe a `dev` por PR de promoção
quando uma campanha fecha com a suíte inteira verde e a revisão de fim de campanha aprovada
(review.md). O PR sai de `sync/promocao-<campanha>`, criada
no commit validado da `dev`, com `--base main` (o registry-guard só isenta `sync/*`). A `main` segue como branch padrão do
GitHub (vitrine estável), então todo PR de trabalho leva `--base dev`.
Unidade de integração: campanha acoplada (tarefas só funcionam juntas, como no GPT Tutor) usa
uma worktree de desenvolvimento criada da `dev` atual conferida e entra na `dev` só ao terminar;
as tarefas compartilham essa worktree e seus checkpoints, e uma campanha nova recebe outra
worktree a partir da `dev` já integrada. Campanha de tarefas independentes (padrão do lab):
uma worktree e um PR para `dev` por tarefa.
`git worktree add -b <branch-da-campanha> <pasta> dev` cria o checkout; registrar base/HEAD,
campanha e tarefa no estado local. Não herdar estado operacional da campanha anterior.

Ao terminar: checks aplicáveis verdes, revisão independente e aceites cumpridos;
Gate 2 antes de commit e autorização própria para push/merge. Integrar por PR para `dev`,
verificar o commit integrado e só então retirar a worktree. Verde não autoriza merge.
Não acumular worktrees antigas só para preservar o snapshot do workflow.

Antes de remover: inventariar diff/index/untracked/ignorados, commits exclusivos, PRs,
PTYs/workers/spawns pendentes e symlinks/junctions. HEAD antigo ou integrado não prova
que o WIP foi entregue. Evidência local útil vai para backup com hashes; código não
integrado e sessões ativas impedem remoção, assim como a pasta citada em `worktrees` ou no
`handoff` de campanha com tarefa não concluída no registro: concluir ou atualizar a tarefa antes. Usar `git worktree remove` sem `--force`;
não apagar branches remotas nem integrar WIP como efeito colateral da limpeza.
Worktrees legadas com código pendente são exceções preservadas até integrar ou arquivar
explicitamente esse código. Não propagá-las só para ocultar drift no verificador.
Arquivar = commit `wip: arquivado` na branch, push e `git worktree remove`; a branch local fica.
Enquanto não estiver no tronco, o hook de início a lista, e antes de uma implementação nova o
agente oferece retomar, integrar por PR, descartar (`git branch -d` só depois de integrada; a
remota fica) ou adiar.

1. Escolher a tarefa do registro (criar com `tarefa` se faltar).
2. Gravar `campanha` e `tarefa` em `.workflow/local/active-task.md`; ao passar a `status: executando`, o hook sincroniza-tarefa.py põe `em execução` no registro.
3. Delegar com `task: <ID>` igual a `tarefa`. Com registro, o delegate-gate.py bloqueia delegação, revisão ou validação sem tarefa aberta e dá o comando de criação.
4. Revisar; o Gate 2 é do usuário (`gate_2: aprovado…`). `gates.py gate1-aprovado` grava `gate_1` e o `gates.py gate2 --aprovador dono` do commit (sem `--pr` e sem `--sha`) grava `gate_2` e `evidencia_de_aceite` (a dos fatos do `cartao2` deste conteúdo, `gate2/<issue>` no `.workflow/local/` do checkout principal, ou `--evidencia`) no `active-task.md` da tarefa; o agente não edita esses campos à mão (#1118).
5. `concluido` com Gate 2 aprovado e `evidencia_de_aceite` preenchida vira `concluída` (o hook espelha; o Stop fecha-tarefa.py cobra se faltar). Sem Gate 2 ou sem evidência, fica `bloqueada` com o motivo em `resultado`; `concluída` nunca reabre sozinha.
Fechada fora do checkout principal (`concluída` ou `descartada`), o `active-task.md` do principal da mesma tarefa vai para `.workflow/local/arquivo/` (#1353).

## Passos de aceite

- Ao iniciar uma tarefa, o coordenador dela (o agente que executa, inclusive o da noite) define de 3 a 7 passos de aceite com `passo TAREFA --definir "…" "…"` e marca cada um com `--feito N` assim que estiver verificavelmente feito (`--desfazer N` volta atrás; `passo TAREFA` sem opção imprime `feitos/total · passo atual`).
- Os passos são o progresso da tarefa que o dono vê no Alethe (linha, detalhe e título do terminal) e, no Claude Code, acima do prompt (mod `tarefa-ativa`, via `campanhas.py ativa`: a `tarefa` do `active-task.md` do checkout; sem ele, nada aparece). `ativa --todas` imprime uma linha por worktree do repositório que tem `active-task.md` (pasta na frente, `830 ▶ ID N/M · passo`; worktree sem arquivo ou com arquivo ilegível é pulada); o painel do mod lista essas linhas no bloco `Em curso` (#830). Revisor e sessão read-only não escrevem passos: propõem o delta ao coordenador.
- `passo` não muda o estado da tarefa; o Gate 2 do dono não muda. Tarefa concluída recusa; `--definir` sobre passo já feito exige `--forcar`.

## Seleção e confirmação

- Só quando o dono pede a escolha: o menu não é oferecido no início da sessão; o painel o substituiu (#833).
- Menu nativo quando a ferramenta de escolha estiver exposta e permitida no modo; senão, menu numerado por mensagem normal.
- Confirmação: título/ID, N restantes, estimativa (não medida ou "a definir"), prioridade, janela e risco.
- Opções: executar agora · reservar · detalhar · voltar. Tarefa bloqueada só admite detalhar ou desbloquear, nunca lançar.
- Não repetir escolha já registrada no registro.
- Uma sessão por campanha (aprovado pelo dono em 23/10/2026, #339): trabalho fora de campanha conta como frente própria. Ao trocar de campanha ou de frente, o estado vai para o registro, o `active-task.md` e o work_state, e a próxima começa com `/clear` ou sessão nova. Motivo: na sessão 9d476570, que juntou seis frentes, `/context` deu 323.3k de 400k, com as mensagens em 293.9k e o custo fixo da sessão em ~29k. A campanha tem dono (#1077): `selecionar` e `paralelo` gravam a sessão que abre em `coordenador_e_sessao` do `active-task.md`; a campanha com tarefa aberta, `worktree` no registro e `status` fora de `concluido` fica ocupada por essa sessão, e o menu do SessionStart e o `next_step` a omitem para as outras (com `--todas`, o painel a mantém). Limite: no fluxo `paralelo` fica gravada a sessão que abriu (`bin/campanhas.py`, última linha do comando), não as sessões abertas com `cd …; claude`. Para liberar: concluir a tarefa ou apagar o campo `worktree` dela no registro.

## Estimativa, janela e reserva

- Estimativa intervalar é NÃO medida: declarar premissas e confiança. Não inventar contagem nem tempo.
- Trabalho longo, repetitivo e de aceite determinístico sugere janela noturna; risco alto, ambiguidade ou ação irreversível sugere janela assistida.
- Trabalho noturno: só vai a tarefa que `elegivel_efetivo` libera (ELEGE-03, #968; seção Elegibilidade); `listar --noite` mostra cada tarefa aberta candidata (janela do dono diferente de `assistida`) como `livre` (pronta, T1/T2, sem PR fora de `prs_historicos` e com Gate 1 válido) ou com o motivo (`bloqueio duro: ...`, `guarda: ...`, não pronta, com PR, nível, sem Gate 1); Gate 1 do dono não solta `assistida` (#721). `listar --rodada` lista só quem vai e fecha com `Noite: N vão, M ficam fora (<grupos>)` e `K sem elegivel: campanhas.py elegivel --faltam`. Coordenação: references/noite.md.
  Marcar: `campanhas.py janela <ID> noite` (tarefa aberta ou campanha; a tarefa com janela própria não muda) ou `tarefa … --janela noite` na criação.
- Reservar só registra preferência: não lança, não agenda. Preflight, quota e aprovação continuam exigidos.

## Elegibilidade (ELEGE-01, #811)

Tarefa, campo opcional `elegivel`: `{"noite": bool, "nuvem": bool, "motivo": "texto não vazio"}`. `noite` e `nuvem` são opcionais; `motivo` é obrigatório. `validar` aceita a ausência e recusa o que não é objeto, chave desconhecida, `noite`/`nuvem` não booleano e `motivo` ausente ou vazio. `elegivel_efetivo(t, c, ids=None, guardas=())` (`bin/campanhas.py`) devolve `(vai à noite?, motivo)`: bloqueio duro vence tudo, até a janela `noite`; janela marcada pelo dono vence `elegivel`; `elegivel` só restringe `noite`, nunca libera `assistida`. Sem `ids` a dependência aberta não é conferida e sem `guardas` a guarda não é conferida. Os bloqueios que vêm dos campos da própria tarefa (`nivel`, `irreversivel`, `estado`, `gate_2`) valem sempre: tarefa `bloqueada`, com `gate_2: pendente` ou com `irreversivel: true` deixa de ir mesmo com `janela: noite`, que antes da ELEGE-04 ia; para as demais tarefas o resultado é o da ELEGE-01. A função não lê disco: quem chama passa `ids` (índice de `validate`) e `guardas_da_candidata(t, cwd)`.

Tarefa, campo opcional `irreversivel` (ELEGE-04, #967): booleano; `true` marca ação irreversível. `validar` aceita a ausência e recusa o que não é booleano.

| ordem | janela da tarefa | `elegivel.noite` | vai à noite? | motivo |
|---|---|---|---|---|
| 1 | qualquer valor | qualquer | não, se nível T0 ou T3 | bloqueio duro: nível |
| 2 | qualquer valor | qualquer | não, se `irreversivel` é `true` | bloqueio duro: ação irreversível |
| 3 | qualquer valor | qualquer | não, se estado `bloqueada` ou `gate_2` `pendente` | bloqueio duro: decisão do dono pendente |
| 4 | qualquer valor | qualquer | não, se há `ids` e dependência da tarefa ou da campanha não concluída | bloqueio duro: espera X, Y |
| 5 | `assistida` | qualquer | não | janela do dono |
| 6 | `noite` | `false` | não | não elegível (E4: só restringe) |
| 7 | `noite` | `true` ou ausente | sim (com guarda, a tarefa para na revisão) | janela do dono |
| 8 | ausente ou `qualquer`, com `guardas` | qualquer | não | guarda: arquivos separados por vírgula |
| 9 | ausente ou `qualquer`, sem `guardas` | `true` | sim | `elegivel.motivo` |
| 10 | ausente ou `qualquer`, sem `guardas` | `false` | não | `elegivel.motivo` |
| 11 | ausente ou `qualquer`, sem `guardas` | ausente | como `effective_janela`: `noite` ou `qualquer` sim, `assistida` não | janela da campanha |

Comando (ELEGE-02, #936): `campanhas.py elegivel ID --noite sim|nao [--nuvem sim|nao] --motivo "..."` grava o campo inteiro na tarefa aberta (troca o anterior); `elegivel ID --limpar` o remove. Sai com 1 e não grava se a tarefa não existe ou está concluída/descartada, se `--noite`/`--nuvem` não é `sim` ou `nao`, se falta `--noite` ou `--motivo`, ou se a noite está ligada (mesma recusa do `janela`, #597). `elegivel --faltam` só lê: lista as tarefas abertas T1/T2 sem o campo (id, nível, título até 60 caracteres) e termina com a contagem; funciona com a noite ligada. A regra de preenchimento está em routing.md.

Automático (ELEGE-08, #1337): `tarefa` e `triar --virar` gravam `elegivel: {"noite": true, "motivo": "triagem automática: ..."}` na tarefa nova quando `elegivel_efetivo`, com `elegivel.noite: true` já posto, não acha bloqueio duro (nível T0/T3, `irreversivel`, `bloqueada`/`gate_2` pendente, dependência aberta) nem janela `assistida` da tarefa; sem isso a tarefa nasce sem o campo e, sendo T1/T2 aberta, continua em `--faltam` (a T3 nasce sem o campo e não aparece lá, pois `--faltam` só lista T1/T2). A guarda não entra (só existe com worktree e `active-task.md`). O código não vê fora do repositório, sessão viva, segredo, settings vivo, guarda conhecida de antemão nem decisão do dono ainda não registrada: a triagem regrava `elegivel ID --noite nao --motivo "..."` antes da seleção da noite (`--irreversivel sim` só para ação irreversível: o veto persiste depois que a sessão acaba). Só tarefas criadas depois da mudança; as já registradas ficam como estão (retroativo é rodada à parte, com `elegivel --faltam`).

Comando (ELEGE-04, #967): `elegivel ID --irreversivel sim|nao` grava `irreversivel: true` (`sim`) ou remove o campo (`nao`). Vem sozinho (não mexe em `elegivel`) ou junto de `--noite`/`--motivo`; não combina com `--limpar` nem `--faltam`. Valem as mesmas recusas: tarefa inexistente, concluída/descartada, valor que não é `sim` ou `nao`, noite ligada.

Gate 1 ausente não entra em `elegivel_efetivo`: fica em `situacao_noite`, na execução. A guarda só é conhecida quando a tarefa já tem worktree e `active-task.md` com `arquivos_permitidos`; antes disso `guardas_da_candidata` devolve vazio e nada barra.

Comando (NOITE-45, #1090): `campanhas.py fila-noite [--sem-triagem] [--fora] [--limite N]` monta de dia a fila da noite, só leitura e sem exigir a noite ligada: as `proposta` T1/T2 com triagem (`elegivel.noite: true` ou janela efetiva `noite`), T1 antes de T2 dentro da prioridade, filtro de repositório, rótulo das rodadas de plano e vagas = teto 20 menos a cota gasta, zeradas com a cota da conta em 90% ou mais. Prévia: o `selecionar` não a segue.

A noite usa `elegivel_efetivo` (ELEGE-03, #968): `situacao_noite` (`listar --noite` e `tomar`) e a lista da rodada passam `ids` e `guardas_da_candidata`; `selecionar`, a contagem da rodada e a abertura (`N noite` de `listar --curto` e `is_night`) passam só `ids`, sem guarda. Na rodada, o grupo de cada tarefa que fica fora é o do motivo: `bloqueio duro`, `guarda`, `janela do dono`, `janela da campanha` ou `não elegível` (qualquer outro motivo). Tarefa `livre` já tomada aparece como `tomada`; o `tomar` anda em rodadas de 2 (`RODADA_NOITE`, PARALELO-08, #1027; regra em noite.md, item 2).

## Escrita

Movido para [campaigns-details.md › Escrita](campaigns-details.md#escrita): um coordenador e um writer por registro, registro só no checkout principal (registry-guard) e conflitos de snapshot.

## Achados

Movido para [campaigns-details.md › Achados](campaigns-details.md#achados): caixa `achados.json`, limite de 3 por tarefa, triagem e `limpar-achados`.

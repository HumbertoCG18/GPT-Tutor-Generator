# Ferramentas: detalhes e medições

Movido de [tooling.md](tooling.md) (PODA-18, #447). Ler ao citar número medido, criar glossário ou ADR, ou rever a paridade de MCPs.

## MCPs por CLI (paridade medida em 30/09/2026)

Iguais nas três: context7, claude-mem (mcp-search).
GitHub e Graphify pelas CLIs gh e graphify. Uso real antes de remover, remedido em 11/10 com
`skills/medir-uso-antes-de-remover/scripts/count_tool_use.py` até 30/09 (a contagem anterior só lia
tool_use e dava zero falso no Codex): github MCP 0/0/0 chamadas (Claude/Codex/AGY; as 28
"github" do Codex são do conector embutido codex_apps) contra gh 491/252; graphify MCP 2/0/0
contra CLI 18/82; chrome-devtools 0/0/0; perssua 0/0/0. O 1 do github no Claude e o ~1 do
graphify no AGY de 30/09 não se reproduzem (hipótese: transcripts rotacionados). Removidos: github (as três),
graphify e chrome-devtools-mcp (Claude, AGY), perssua (Claude; segue desligado no
Codex e no AGY). O chrome-devtools continua via plugin ECC no Claude e no Codex.
Codex: node_repl (MCP, sem `enabled` = ativo) e o plugin codex-app-tools seguem ativos; cua_repl
fica desligado (`enabled = false`), assim como graphify e perssua.
Readicionar: claude mcp add perssua -s user -e PERSSUA_MCP_SOURCE=... -- cmd.exe /d /s
/c npx -y @perssua/mcp; graphify MCP com graph.json do projeto como argumento.
Backups: ~/.claude.json, ~/.codex/config.toml e ~/.gemini/config/mcp_config.json com
sufixo .bak-paridade-20260930-011932 (e .bak-github-mcp-20260930-004949).

## Número medido

Número medido citado em doc ou eval vem com três marcas: N (amostras ou rodadas), faixa (min–max ou IC)
e limitador (o que não foi medido). Com N=1 a faixa escreve-se `faixa n/d (N=1)`. Contagem exata de itens observados (achados, rodadas,
sessões) dispensa faixa; mediana com mínimo e máximo vale como faixa. Sem as três, o número
é só indício: não serve de decisão.
Antes de citar, responder: rodou como roda de verdade (build, flags e cache de produção)? contou erros e falhas, não só o tempo? o trabalho aconteceu dentro da região medida (cache, lazy load, processo em background)? alternou A/B em vez de A depois B? (origem: pstack `benchmark-checklist`, perguntas 2, 4, 7 e alternância da 5).

## Glossário e ADR leve

Não por padrão. Um projeto ganha glossário só com termo sobrecarregado comprovado: o mesmo termo com dois significados que já geraram erro ou retrabalho registrado (issue, revisão, handoff). Sem esse registro, não criar.
- Onde: seção `## Glossário` no mapa de fontes do projeto (`.mex/ROUTER.md` quando existir), linkada do próprio mapa; sem arquivo novo, sem glossário global no laboratório.
- Formato mínimo: `termo: significado adotado; o que não é; fonte`. Uma linha por termo. ADR leve: só decisão que contradiz o óbvio do código, 3 linhas (contexto, decisão, gatilho de revisão), na mesma seção.
- Manutenção: termo sem consulta no período de medição sai (mesma regra de remoção de skill).
- Medição de consultas reais: contar leituras do ROUTER depois de criado o glossário, não grep do termo. `python skills/medir-uso-antes-de-remover/scripts/count_tool_use.py '\.mex/ROUTER\.md' --in-args` por projeto, antes e depois (`--until` fixa a data de corte). Consulta ao glossário = leitura do ROUTER em sessão cujo tema contém o termo; a contagem do arquivo inteiro é teto, não consulta ao glossário. Janela e limiar de remoção: definir ao criar o primeiro glossário; hoje 🔴 sem dado (nenhum glossário existe).

## Codex notify ao fim do codex exec (CODEX-20, #1162)

Medido em 29/11/2026, `codex-cli 0.169.0`, 5 chamadas em série. O `notify` vai só por `-c notify=["python", "<sonda>"]` com `--ignore-user-config`; `~/.codex` não foi tocado. Cada chamada: `codex exec --json --ephemeral --skip-git-repo-check --ignore-user-config -s read-only -C <pasta vazia> -c notify=... "Responda apenas: ok"`; B acrescenta `-m modelo-inexistente`.

- A (sucesso, exit 0 e `turn.completed`): disparou em 3 de 3 (A1, A2, A3); N=3; faixa do atraso da sonda contra o evento `turn.completed` do `--json`: 0,08–0,09 s. Tipo recebido: `agent-turn-complete`.
- B (erro, `-m modelo-inexistente`, `turn.failed`, exit 1): não disparou, 0 de 1; N=1, `faixa n/d (N=1)`. Só esse erro foi medido (modelo não suportado na conta ChatGPT).
- C (sucesso, para comparar a hora): disparou, 1 de 1; N=1, `faixa n/d (N=1)`; 0,07 s depois do `turn.completed`.
- O `notify` dispara antes do fim do processo (−1,34 a −0,64 s contra o exit) e o `codex exec` não espera o programa do `notify`: o `fim` da sonda (3 s depois) apareceu depois do processo terminar nas 4 chamadas que dispararam. Aviso de fim não pode contar com o `notify` ter terminado quando o `codex exec` sai.
- Limitador: config de usuário ignorado (só a via `-c`); prompt curto, modelo padrão em A e C; o `notify` do `config.toml` vivo, o TUI, `exec resume` e `exec review` não foram testados; outros erros além do modelo inexistente não foram medidos; a janela de espera foi 10 s depois do fim do processo.
- Decisão: o `notify` serve de aviso de fim de chamada Codex bem-sucedida (3 de 3 em A, 1 de 1 em C). Não serve de aviso de erro: em B não disparou, o erro precisa do exit do processo (1) ou do `turn.failed` no `--json`. Não serve de fim da noite: ele dispara no processo `codex exec`, e o coordenador da noite é o Claude Code (`noite.md`).
- Follow-up do dono (não implementado, guarda): o ponto de encaixe de qualquer aviso (`references/noite.md`, mod `campanha-cmd`, Alethe) fica a decidir.
- Ressalva de execução: o `git-lock` (regra `DYNAMIC` de `hooks/git-lock.py`) pergunta por um `codex exec` sem aspas no Bash, porque lê o `exec` como a chamada montada (falso positivo; a medição não roda git; a ESTABILIZA-50, #1214, trata disso). A chamada rodou por `medir.py` (subprocess), com autorização do dono no Gate 1 de 29/11 para as 5 chamadas; um script local não torna outra chamada autorizada.

## LSP de pyright e TS para o agente (LINT-05, #1267)

Medido em 30/11/2026, Claude Code `2.1.332`. Objetivo: o agente recebe o diagnóstico de pyright e de TS logo depois de cada Edit, sem rodar o CI.

- Plugins oficiais: o marketplace `claude-plugins-official` já traz `pyright-lsp` (`pyright-langserver --stdio`) e `typescript-lsp` (`typescript-language-server --stdio`), com `lspServers` no `plugin.json`. O lab não tem plugin próprio para isso. Em 30/11 só `rust-analyzer-lsp@claude-plugins-official` estava ligado.
- Binários: os plugins só chamam o servidor; não instalam nada. Instalar com `npm install -g pyright@1.1.414 typescript-language-server@6.1.0 typescript@6.0.3` (precisa de node `>=22.22.2`; a máquina tem `v24.22.1`). O `pyright` `1.1.414` é a mesma versão de `bin/pyright_guardas.py`.
- Plugins: `claude plugin install pyright-lsp@claude-plugins-official` e `claude plugin install typescript-lsp@claude-plugins-official`. Ou colar em `~/.claude/settings.json`, dentro de `enabledPlugins`, a linha `"pyright-lsp@claude-plugins-official": true, "typescript-lsp@claude-plugins-official": true`. Colar a linha só liga os plugins: não substitui o `npm install -g` dos binários. Settings vivo e instalação global ficam com o dono; reiniciar a sessão depois.
- TS 6.0.3 contra 7.0.2: `typescript@latest` (`7.0.2`) só traz o bin `tsc`, sem `tsserver`; o `typescript-language-server` precisa do `lib/tsserver.js` do `6.0.3`. O CI segue no `7.0.2` (`.github/workflows/suite.yml`, `TSC_VERSION`). Com o `6.0.3`, `tsc --noEmit` dá os mesmos 9 erros de `ci/tsc-baseline.txt`, pela config do CI e pelo `tsconfig.json` da raiz.
- `tsconfig.json` da raiz: só `{"extends": "./ci/tsconfig-mods.json"}`. Sem ele, o tsserver abre `plugins/**/*.ts` num projeto inferido, que não vê `ci/tsc-stub.d.ts` e dá `TS2307` em `claude-code`. O `include` herdado é resolvido a partir de `ci/`. O CI não muda, porque passa `-p ci/tsconfig-mods.json`.
- Divergência do pyright: não há `pyrightconfig.json` (é nome de guarda). O pyright do LSP usa o padrão e o Python da máquina (3.11); o CI usa `--pythonversion 3.13`. Um diagnóstico do LSP pode divergir do CI nesse ponto.
- Risco no Windows: há vários relatos de LSP de plugin com `spawn ENOENT`, porque o spawn não acha o shim `.cmd` do npm. A correção na `2.1.332` não está confirmada. O `ENOENT` também sai quando o binário do item "Binários" não está instalado: antes de culpar o shim, conferir se o executável está no `PATH` do processo (`where.exe pyright-langserver` e `where.exe typescript-language-server`). Sintoma: nenhum diagnóstico depois do Edit; `claude --debug` mostra o `ENOENT`.

Medição (pendente: depende do dono instalar, ligar os plugins e reiniciar):
1. `claude plugin list` mostra `pyright-lsp` e `typescript-lsp` com `✔ enabled`.
2. Editar com Edit um `.py` de rascunho com `x: int = "a"`: o lembrete de diagnóstico traz `reportAssignmentType`.
3. Editar um `.ts` de rascunho em `plugins/` com `import type { EngineInterface } from 'claude-code'` e `const n: number = null`: o diagnóstico traz `TS2322` e não traz `TS2307`. Com `tsc` 6.0.3 num rascunho, a config do CI dá só `TS2322`; sem ela sai também `TS2307 Cannot find module 'claude-code'`. O TS 6 já liga `strict` sozinho, por isso só a ausência de `TS2307` prova que o tsserver leu o `tsconfig.json` e o stub.
4. A ferramenta `LSP` (`hover` ou `documentSymbol`) responde nos dois arquivos, e `goToDefinition` em `EngineInterface` leva a `ci/tsc-stub.d.ts`.
5. Falha: `claude --debug` com `ENOENT` no spawn. Antes, conferir com `where.exe pyright-langserver` e `where.exe typescript-language-server` se o binário está no `PATH` do processo; só com o binário achado o `ENOENT` confirma o risco do shim `.cmd`. O relatório traz o erro literal. Desfazer os rascunhos no fim.

## MCP de documentação da OpenAI no Codex (CODEX-21, #1163)

Conferido em 03/12/2026, `codex-cli 0.169.0`, num `HOME` de rascunho (o `~/.codex` do dono não foi tocado). Linha pronta para o dono rodar no PC:

```
codex mcp add openaiDeveloperDocs --url https://developers.openai.com/mcp
```

- O que grava: `[mcp_servers.openaiDeveloperDocs]` com `url = "https://developers.openai.com/mcp"` no `~/.codex/config.toml`, e mais nada. Conferir com `codex mcp list` (a linha sai `enabled`, `Auth` `Unknown`). Desfazer com `codex mcp remove openaiDeveloperDocs`.
- Login: a página oficial (`https://developers.openai.com/learn/docs-mcp.md`, lida em 03/12) diz que o servidor é só de documentação, com busca e leitura de páginas, e não chama a API da OpenAI; não cita login nem chave. O `codex mcp add` avisa que o servidor "may or may not require login": se pedir, `codex mcp login openaiDeveloperDocs`.
- `verify.py`: não acusa nada. O `unpinned_mcp` só olha servidor que roda por `npx`, e o `APPROVED` do `config_drift` não lista `mcp_servers`. O `node_repl` segue exigido como antes.
- Paridade: só o Codex ganha esse MCP; Claude e AGY ficam como em "MCPs por CLI" acima.
- Fora daqui (decisão do dono): a página sugere um trecho no `AGENTS.md` para o Codex usar o servidor sem pedido explícito. Sem o trecho, é preciso pedir a consulta. Ele entraria no texto sempre carregado, que tem teto (`FIXED_CONTEXT_CAP` em `verify.py`).
- Limitador: o proxy da nuvem bloqueia `developers.openai.com`. Não foram medidos o servidor de fato (resposta, lista de ferramentas) nem o custo de contexto das ferramentas no Codex.

Medição no PC, depois da linha:
1. `codex mcp list` mostra `openaiDeveloperDocs` `enabled`.
2. Numa sessão do Codex, `/mcp` lista as ferramentas do servidor; anotar os nomes e a quantidade.
3. Uma pergunta que precise da documentação, pedindo para consultar o servidor, chama a ferramenta e responde com a página citada. Falha (timeout, login pedido) entra com o erro literal.

## Codex exec em projeto não confiável, worktree e cópia fora do git (CODEX-13, #1159)

Medido em 03/12/2026, `codex-cli 0.169.0` no Linux da nuvem. O modelo era um servidor falso local, sem chamada à OpenAI; cada rodada usou um `HOME` de rascunho novo (o `~/.codex` do dono não foi tocado). Cada rodada: `codex exec --json --ephemeral -s read-only -C <pasta> "Responda apenas: ok"`. O projeto de teste tinha `.codex/config.toml` (um `developer_instructions` marcador e um MCP local) e um agente em `.codex/agents/`. Contou como carregado: o MCP subiu, a ferramenta dele e os dois marcadores chegaram no pedido ao modelo. N=3 por caso, contagem exata, sem faixa.

- Controle, repo confiável (`[projects."<pasta>"] trust_level = "trusted"`): config, MCP e agente do projeto carregaram em 3 de 3.
- Repo git sem entrada em `projects`: perdeu os três em 3 de 3. Exit 0 e o turno termina; o único sinal é o aviso no stderr "Untrusted project-local configuration is disabled".
- Worktree de um repo confiável (`git worktree add`): carregou os três em 3 de 3. A confiança do repo principal vale para a worktree, sem entrada nova.
- `--trust` num repo sem entrada: carregou os três em 3 de 3 e gravou `trust_level = "trusted"` para a pasta no `config.toml` do usuário, mesmo com `--ephemeral`.
- Projeto marcado `untrusted` com `--trust`: exit 1 em 3 de 3 ("is marked as untrusted. Update its trust setting first"), sem turno.
- Cópia fora do git (como a cópia congelada do astra-review, `--cd <cópia> --skip-git-repo-check`), com o repo de origem confiável: perdeu os três em 3 de 3. Com a pasta-mãe da cópia confiável, também perdeu em 3 de 3. Com `--trust`, carregou em 3 de 3 e gravou uma entrada para aquela cópia.
- O `config.toml` do usuário (perfil, provedor) carregou em todos os casos; só a camada do projeto depende da confiança.

O que isso quer dizer no lab:
- Revisão e noite numa worktree de `alw-wt/` herdam a confiança do lab, se o lab estiver confiável no `~/.codex/config.toml` do PC (não conferido daqui).
- O astra-review roda o Codex na cópia congelada, uma pasta temporária nova por rodada (`execute` em `plugins/astra-review/scripts/astra_review.py`). Nela o revisor não carrega `.codex/agents` nem `.codex/config.toml` do lab. O `--trust` resolveria, mas gravaria uma entrada nova no `config.toml` do usuário a cada rodada. Mexer no astra-review é guarda: decisão do dono, não implementado.
- Limitador: Linux, não Windows; só `codex exec` (não o TUI); provedor falso; `~/.codex/agents` do usuário não testado. Scripts e resultados das 24 rodadas ficaram fora do repo.

# Inventário do ~/.claude por item (ESTRUTURA-01, #1426)

- Medido em 2026-12-11 02:40:00 UTC. Janela: 2026-11-11 a 2026-12-10 (UTC, 30 datas; o último dia pode estar parcial).
- Cobertura dos transcripts: 11318 arquivos, 1251662 linhas, 142687 candidatas; sem timestamp 15824; fora da janela 92705; JSON inválido 0.
- Comandos: `python .workflow/local/e01/uso.py --saida .workflow/local/e01/uso.json`; `python .workflow/local/e01/itens.py --gerar references/estrutura-claude.md --uso .workflow/local/e01/uso.json`; `python .workflow/local/e01/itens.py --conferir references/estrutura-claude.md`.
- sha256 `itens.py`: `1b26c6ff0eed229f758e353a5e664fe564b1196dd9e2f20869be207f352beec3`; `uso.py`: `83dcaa4f4688e155a70825a474c2b4c7dacfaff6e35e323998a99c8afbca9e3b`.
- Fora do inventário: permissões, `env`, `mcpServers`, `statusLine` e os scripts de `hooks/`, `bin/` e `scripts/`.
- Classe `morto` da issue virou o destino "apagar após confirmação do dono" (só agente, skill ou comando com uso 0). Sincronizada nunca recebe esse destino.
- Apagar com "(antes, tirar de …)": o item ainda está em `claude/ecc_seletivo.py` (AGENTS, SKILLS ou COMMANDS) ou em `deployed-skills.json` (cli claude). Sem tirar o item desse manifesto antes, `ecc_seletivo.py check` falha (o `apply` repõe o item) ou o deploy mantém o arquivo.
- Hooks com log próprio (`marcas.py`, `tamanho.py`): uso "não medido nos transcripts"; o log fica em `.workflow/local/`.
- Destinos: "fica em ~/.claude"; ESTRUTURA-02 (regra do lab, com paths); ESTRUTURA-04 (guarda genérica, managed-settings.d); ESTRUTURA-05 (regra genérica, ~/.claude/rules/). "(a confirmar)" marca dúvida.
- Origem: "cópia do lab" (hash ou árvore igual ao lab), "sincronizada" (synced/, recriada pelo app), "ECC" (prepared() do ecc_seletivo), "plugin", "própria".


## Agentes

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `architect` em `architect.md` | genérico | 8 | ECC | (a confirmar) |
| `build-error-resolver` em `build-error-resolver.md` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `code-architect` em `code-architect.md` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `code-explorer` em `code-explorer.md` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `code-reviewer` em `code-reviewer.md` | genérico | 253 | ECC | (a confirmar) |
| `haiku-ops` em `haiku-ops.md` | só do lab | 1 | cópia do lab | (a confirmar) |
| `investigador` em `investigador.md` | só do lab | 112 | cópia do lab | (a confirmar) |
| `planner` em `planner.md` | genérico | 7 | ECC | (a confirmar) |
| `python-reviewer` em `python-reviewer.md` | genérico | 48 | cópia do lab | (a confirmar) |
| `refactor-cleaner` em `refactor-cleaner.md` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `security-reviewer` em `security-reviewer.md` | genérico | 7 | ECC | (a confirmar) |
| `tdd-guide` em `tdd-guide.md` | genérico | 0 | cópia do lab | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `typescript-reviewer` em `typescript-reviewer.md` | genérico | 13 | ECC | (a confirmar) |
| `worker` em `worker.md` | só do lab | 315 | cópia do lab | (a confirmar) |

## Skills

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `archify` em `archify` | pessoal | 2 | própria | fica em ~/.claude |
| `built-in-browser` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/built-in-browser` | genérico | 0 | sincronizada | fica em ~/.claude |
| `canvas-design` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/canvas-design` | genérico | 0 | sincronizada | fica em ~/.claude |
| `chrome-browser` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/chrome-browser` | genérico | 0 | sincronizada | fica em ~/.claude |
| `computer-use` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/computer-use` | genérico | 0 | sincronizada | fica em ~/.claude |
| `deep-research` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/deep-research` | genérico | 0 | sincronizada | fica em ~/.claude |
| `docs` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/docs` | genérico | 0 | sincronizada | fica em ~/.claude |
| `docx` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/docx` | genérico | 0 | sincronizada | fica em ~/.claude |
| `google-workspace` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/google-workspace` | genérico | 0 | sincronizada | fica em ~/.claude |
| `graphify` em `graphify` | pessoal | 0 | própria | apagar após confirmação do dono |
| `heredoc-git-bash-windows` em `heredoc-git-bash-windows` | genérico | 0 | cópia do lab | apagar após confirmação do dono (antes, tirar de `deployed-skills.json`) |
| `import-memory` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/import-memory` | genérico | 0 | sincronizada | fica em ~/.claude |
| `learn` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/learn` | genérico | 0 | sincronizada | fica em ~/.claude |
| `living-docs-governance` em `living-docs-governance` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `manutencao` em `manutencao` | só do lab | 2 | cópia do lab | (a confirmar) |
| `mcp-builder` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/mcp-builder` | genérico | 0 | sincronizada | fica em ~/.claude |
| `medir-uso-antes-de-remover` em `medir-uso-antes-de-remover` | genérico | 1 | cópia do lab | (a confirmar) |
| `mex-check-falso-positivo` em `mex-check-falso-positivo` | genérico | 0 | cópia do lab | apagar após confirmação do dono (antes, tirar de `deployed-skills.json`) |
| `morning` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/morning` | genérico | 0 | sincronizada | fica em ~/.claude |
| `orch-fix-defect` em `orch-fix-defect` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `orch-pipeline` em `orch-pipeline` | só do lab | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |
| `pdf` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/pdf` | genérico | 0 | sincronizada | fica em ~/.claude |
| `pptx` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/pptx` | genérico | 0 | sincronizada | fica em ~/.claude |
| `skill-creator` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/skill-creator` | genérico | 0 | sincronizada | fica em ~/.claude |
| `systematic-debugging` em `systematic-debugging` | genérico | 0 | cópia do lab | apagar após confirmação do dono (antes, tirar de `deployed-skills.json`) |
| `tdd-enxuto` em `tdd-enxuto` | genérico | 1 | cópia do lab | (a confirmar) |
| `web-artifacts-builder` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/web-artifacts-builder` | genérico | 0 | sincronizada | fica em ~/.claude |
| `xlsx` em `synced/0c8d2158-3daa-4cde-b770-b43f489d15de_361569a8-8904-4cbf-a1f7-97a1b6180cd4/xlsx` | genérico | 0 | sincronizada | fica em ~/.claude |

## Comandos

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `orch-fix-defect` em `orch-fix-defect.md` | genérico | 0 | ECC | apagar após confirmação do dono (antes, tirar de `ecc_seletivo.py`) |

## Hooks

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `Notification: (todos): claude-presence` | pessoal | não mensurável: carregado sem chamada | própria | fica em ~/.claude |
| `PostToolUse: Read\|WebFetch: injecao.py` | genérico | não mensurável: carregado sem chamada | própria | ESTRUTURA-04 |
| `PostToolUse: Write\|Edit: sincroniza-tarefa.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `PostToolUseFailure: Bash\|PowerShell: repeticao.py` | genérico | não mensurável: carregado sem chamada | própria | ESTRUTURA-04 |
| `PreToolUse: Agent: agent-guard.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `PreToolUse: Bash\|PowerShell\|Write\|Edit\|MultiEdit\|NotebookEdit\|Agent: integridade.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `PreToolUse: Bash\|PowerShell\|Write\|Edit\|MultiEdit\|NotebookEdit\|Read\|Grep: pretool.py` | genérico | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `PreToolUse: Write\|Edit\|Bash\|Read\|Grep\|Glob\|WebSearch\|WebFetch\|Task: claude-presence` | pessoal | não mensurável: carregado sem chamada | própria | fica em ~/.claude |
| `PreToolUse: mcp__alethe__alethe_delegate: delegate-gate.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `SessionEnd: (todos): claude-presence` | pessoal | não mensurável: carregado sem chamada | própria | fica em ~/.claude |
| `SessionStart: (todos): claude-presence` | pessoal | não mensurável: carregado sem chamada | própria | fica em ~/.claude |
| `SessionStart: startup: repor-podas.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `SessionStart: startup\|resume\|clear\|compact: campanhas-sessao.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `SessionStart: startup\|resume\|clear\|compact: integridade.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `Stop: (todos): claude-presence` | pessoal | não mensurável: carregado sem chamada | própria | fica em ~/.claude |
| `Stop: (todos): fecha-tarefa.py` | só do lab | não mensurável: carregado sem chamada | própria | (a confirmar) |
| `Stop: (todos): marcas.py` | pessoal | não medido nos transcripts: log próprio em .workflow/local/marcas.jsonl | própria | fica em ~/.claude |
| `Stop: (todos): tamanho.py` | pessoal | não medido nos transcripts: log próprio em .workflow/local/tamanho.jsonl | própria | fica em ~/.claude |
| `UserPromptSubmit: (todos): claude-presence` | pessoal | não mensurável: carregado sem chamada | própria | fica em ~/.claude |

## Regras

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `nenhuma` | — | não mensurável: pasta vazia | — | — |

## Seções do CLAUDE.md

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `## Camadas` | pessoal | não mensurável: carregado sem chamada | cópia do lab | fica em ~/.claude |
| `## Conselheiro` | pessoal | não mensurável: carregado sem chamada | cópia do lab | fica em ~/.claude |
| `## Foco (TDAH)` | pessoal | não mensurável: carregado sem chamada | cópia do lab | fica em ~/.claude |
| `## Marcas` | pessoal | não mensurável: carregado sem chamada | cópia do lab | fica em ~/.claude |
| `## Processo e limites` | só do lab | não mensurável: carregado sem chamada | cópia do lab | (a confirmar) |
| `## Saída` | pessoal | não mensurável: carregado sem chamada | cópia do lab | fica em ~/.claude |
| `## Voz` | pessoal | não mensurável: carregado sem chamada | cópia do lab | fica em ~/.claude |

## Plugins

| item | classe | uso 30d | origem | destino |
|---|---|---|---|---|
| `astra-review@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `campanha-cmd@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `cc-safety-net@cc-marketplace` | genérico | 0 | plugin | (a confirmar) |
| `claude-mem@thedotmack` | genérico | 169 | plugin | (a confirmar) |
| `codex@openai-codex` | genérico | 0 | plugin | (a confirmar) |
| `cota-alerta@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `cowork-plugin-management@synced` | genérico | não mensurável: sem instalação registrada | sincronizada | fica em ~/.claude |
| `design@synced` | genérico | não mensurável: sem instalação registrada | sincronizada | fica em ~/.claude |
| `desktop-commander@synced` | genérico | não mensurável: sem instalação registrada | sincronizada | fica em ~/.claude |
| `drift-sistema@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `ecc@ecc` | genérico | 0 | ECC | (a confirmar) |
| `engineering@synced` | genérico | não mensurável: sem instalação registrada | sincronizada | fica em ~/.claude |
| `gate2-pergunta@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `lab-alerta@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `pdf-viewer@synced` | genérico | não mensurável: sem instalação registrada | sincronizada | fica em ~/.claude |
| `pergunta-codigo@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `ponytail-nivel@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `ponytail@ponytail` | pessoal | 0 | plugin | fica em ~/.claude |
| `pyright-lsp@claude-plugins-official` | genérico | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `resposta-teto@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `rota@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `rust-analyzer-lsp@claude-plugins-official` | genérico | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `tarefa-ativa@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `teste-guard@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `typescript-lsp@claude-plugins-official` | genérico | não mensurável: carregado sem chamada | plugin | (a confirmar) |
| `workflow-tweaks@agent-workflow-lab` | só do lab | não mensurável: carregado sem chamada | plugin | (a confirmar) |

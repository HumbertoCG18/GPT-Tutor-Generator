# Papéis usados inline

Estes arquivos são contratos de execução, não prova de registro ou disponibilidade de subagentes nativos. Quando o papel nativo não estiver exposto, ler sua definição e executar a etapa inline na sessão atual.

O frontmatter `model`/`tools` dos papéis importados do ECC preserva metadados de origem Claude. No uso inline, ignorar esses campos: usar somente as ferramentas realmente expostas pela CLI e o executor definido em [workflow.md](../workflow.md). Fable/Astra seguem esse roteamento; ler um papel não troca o modelo da sessão nem autoriza uma chamada adicional.

- [tdd-guide.md](tdd-guide.md): teste primeiro, inline, pela skill `tdd-enxuto` (só quando o caminho de teste é barato e claro); a implementação delegada é do `worker`.
- [python-reviewer.md](python-reviewer.md): revisão do diff Python delimitado.
- [codex-leitor.md](codex-leitor.md): leitura no Codex (planejar, revisar, investigar, validar, auditar e buscar código), sem implementar.
- [escritor.md](escritor.md): documentação restrita aos alvos aprovados e pesquisa com fontes, no Codex ou no AGY por escolha.

As instruções do projeto e os Gates 1/2 continuam aplicáveis. Não inventar chamadas de subagente ou substituir ferramentas por nomes de outra CLI. Se faltar uma capacidade necessária, registrar o bloqueio e o próximo passo no handoff.

## Subagentes nativos do Claude Code

Estes três não são papéis inline: são subagentes nativos do Claude Code, instalados em `~/.claude/agents/` pelo [deployed-skills.json](../deployed-skills.json). O `model` vem do frontmatter de cada arquivo.

- [worker.md](worker.md) (sonnet): tarefa T1/T2 a partir de um brief completo.
- [haiku-ops.md](haiku-ops.md) (haiku): tarefa operacional totalmente especificada.
- [investigador.md](investigador.md) (sonnet): investigação somente leitura.

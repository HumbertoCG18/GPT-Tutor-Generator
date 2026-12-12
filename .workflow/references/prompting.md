# Prompting: regras comuns e diferenças por modelo

Usar ao escrever ou ajustar prompt, instrução ou agente para Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2 ou gpt-6-astra (Codex). Não usar para escolher modelo ou rota (routing.md) nem para medir qual regra rende.
Ler uma vez ao iniciar tarefa substantiva; não recarregar por mensagem. Alias e ID de modelo: routing-details.md:55-57.

## Regras comuns

- O esforço de raciocínio se ajusta pelo nível de esforço configurado (Claude: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5 e https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2; Codex: https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide.md)
- Continuar até concluir a tarefa de ponta a ponta, em vez de parar no meio (Claude: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2 e https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5; Codex: https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide.md)

## Opus 5.5

Fonte: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5; lido em 2026-11-15
- Esforço padrão `medium`: "Start at `medium`, the default on Claude Opus 5.5".
- `thinking` desligado dá 400: "Claude Opus 5.5 returns a 400 error for it".
- Texto colado vai marcado com tags: "Wrap each pasted block in an opening and a closing tag".
- Progresso entre chamadas vem em blocos `thinking`: "these notes come back as progress-update `thinking` blocks rather than `text` blocks".
- Não pedir o raciocínio escrito na resposta: "might be declined with the `reasoning_extraction` refusal category".

## Sonnet 5.5

Fonte: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5; lido em 2026-11-15
- Esforço padrão `high` na API ("Start at `high`"); `medium` para agentic bem especificado: "start at `medium` for well-specified tasks".
- `between_tools` é o menor nível de thinking: "send `thinking: {"type": "between_tools"}`"; com `xhigh` ou `max` dá 400.
- Verificação em código: "run a real check that exercises the change before reporting it done".
- Nome de ferramenta com caixa diferente: "a name that differs only in letter case, such as `bash` for `Bash`".
- Texto do usuário nunca dentro de `tool_result`: "Never put user text inside a `tool_result` block."
- Não pedir o raciocínio escrito na resposta: "they invite `reasoning_extraction` declines".

## Haiku 5.5

Fonte: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5; lido em 2026-11-15
- Esforço padrão `medium`: "`medium` is the default".
- `budget_tokens` dá 400: "a request that sets `budget_tokens` returns a 400 error".
- Sem server-side fallback: "Claude Haiku 5.5 has no server-side fallback".
- Com ferramenta de busca, dar a data de hoje no prompt: "also give it today's date".
- Verificação em código: "sometimes reports a code change as done without running a check".
- Texto do usuário nunca dentro de `tool_result`: "Never put user text inside a `tool_result` block."
- Instrução nova só em conversa nova ou no último turno: "Add it to new conversations only"; "put them in the newest turn".

## Fable 5.2

Fonte: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2; lido em 2026-11-15
- Esforço padrão `high`: "Start at `high`, the default for Claude Fable 5.2 on the Claude API".
- Terminar a tarefa inteira: "Please avoid stopping while you still owe work the user asked for."
- Dono do código: "If you want the model to improve the structure as it works, say that the code is its own".
- Subagentes: "subagents can account for a large part of what a session costs".
- Relatório autocontido: "the report needs to make sense on its own".
- Não pedir o raciocínio escrito na resposta: "remove those instructions" (categoria `reasoning_extraction`).
- Instrução nova só em conversa nova ou no último turno: "Make these changes in new conversations only"; "put them in the newest turn".
- Motivo da regra de "nunca": "The model treats an instruction that contains “never” as absolute"; reescrever "with their scope and reason".

## gpt-6-astra (Codex)

Fonte: https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide.md; lido em 2026-11-15
- gpt-6-astra: não localizado nas fontes consultadas; nenhuma recomendação do guia vale para ele.
- O guia documenta `gpt-5.3-codex` e `gpt-5.1-Codex-Max`, não gpt-6.
- Regra do lab, não do guia: modelo novo entra como seção nova, liga ACH-0213, sem número de versão inventado.

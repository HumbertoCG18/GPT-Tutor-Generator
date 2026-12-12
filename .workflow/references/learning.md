# Aprendizado: padrões repetidos em ativos

Usar quando o pedido for aprender com sessões, transformar padrão repetido em regra, comando ou skill, ou ao encerrar campanha com atrito recorrente. Não usar para implementação comum, depuração isolada ou ferramenta externa (esta segue capabilities.md).

Inventariar antes de propor: skills, comandos e agentes ativos nas três CLIs (../deployed-skills.json), instruções pessoais, workflow.md e references, regras e skills do projeto (AGENTS.md, .claude/rules, .claude/skills). Candidato já coberto estende o dono existente; nunca criar quase-duplicata nem segundo dono para a mesma fase.

Evidência, nesta ordem: conversa atual, tracker/handoff, issues e PRs, histórico git, transcrições de sessão. Candidato forte tem duas ou mais ocorrências, entrada estável, saída clara e condição de parada. Fluxo (mesma sequência de passos) visto em 2 ocorrências vira proposta no formato do último parágrafo, nunca skill criada sozinha; a 2ª ocorrência é o gatilho, não a decisão de forma. Ocorrência única não basta, salvo pedido explícito do usuário para aquele fluxo. Não usar dado pessoal ou sensível como exemplo no ativo gerado.

Pontuar cada candidato por frequência, custo (tempo, tokens, atenção), risco de execução inconsistente, estabilidade e cobertura atual. Escolher a menor forma que resolve: linha em regra ou reference existente; reference sob demanda; script, quando a sequência é determinística e dispensa LLM; comando; skill; agente. "Nada a criar" é resultado válido quando a evidência é fraca. Erro que se repete não entra nessa escolha: segue a escada de tooling.md (check mecânico primeiro, texto depois).

Script, lint ou hook só entra se o check novo falha num erro real que já aconteceu: citar o caso. Sem esse caso, a lição fica como texto (origem: pstack `correct`, SKILL.md:26); o que cada regra do núcleo tem hoje como imposição está em references/imposicao.md.

Propor antes de mudar: achados (evidência, frequência), mudanças recomendadas com dono e forma, pulados com motivo, e o que precisa de mais evidência. A criação segue delivery.md (issue, Gates 1/2). Só se gera arquivo de skill depois que este filtro escolher skill; skill global nunca é editada automaticamente. Cada lição (cada achado da proposta) responde, em uma linha cada e nesta ordem: 1) o que deveria acontecer; 2) o que aconteceu de fato; 3) por que diferiu, pelo mecanismo e não pelo humor; 4) o que fazer igual ou diferente da próxima vez, em regra concreta e conferível. A 4ª resposta obedece ao filtro de Candidato forte, acima.

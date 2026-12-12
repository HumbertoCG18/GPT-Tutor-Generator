# Enxame experimental

Somente tarefas independentes, até três trabalhadores, sem recursão. Uma cópia por escritor ou arquivos disjuntos; portas, saída de build, bancos e serviços também isolados ou serializados, porque worktree separa só arquivos. Na dúvida sobre conflito entre tarefas, rodar em série. Lockfile e configuração compartilhada têm um único dono; os outros trabalhadores pedem a mudança a ele. Integração serial pelo coordenador. Usar o mesmo modelo e esforço nos braços individual/enxame para avaliar concorrência; trocar por modelo mais barato é outro experimento. Comparar aceite, regressões, tempo de parede e uso reportado. Uma execução por braço não prova confiabilidade geral nem economia de assinatura.

Antes de abrir o enxame, `python bin/campanhas.py sobreposicao [ARQUIVO ...]` lista PRs abertos que tocam os arquivos dos trabalhadores (só leitura; sem argumento, usa o diff da branch contra dev).

# Duet e sessão local

O Claude Duet, que roda na nuvem, e a sessão local trabalham para o mesmo destino, a `dev`, em tarefas diferentes. Esta regra vem da DUET-01 e da FUNDO-01 (#1311, #1148). Em 02/12, as duas sessões corrigiram o mesmo defeito na mesma branch, e o push local foi recusado.

- Tronco: `dev-claude-duet` é o tronco do Duet, como `dev-noite` é o da noite. Só o Duet grava nele. O `pre-push` recusa push desta máquina para esse tronco (DUET-02, hooks/README.md).
- Branch: cada tarefa do Duet sai do tronco em `<tipo>/<N>-<slug>`, com issue e `active-task.md`. A sessão local trabalha em branch própria, a partir da `dev`.
- Revisão: quem revisa o trabalho do outro comenta os achados no PR e não corrige na branch dele.
- Promoção: o tronco vai para a `dev` por PR. Como `dev-claude-duet` não tem número de issue, duas coisas são exigidas antes do merge:
  - a sessão local revisa o PR inteiro e publica nele `VEREDITO: <veredito> @ <sha de 40>`. O veredito é o da última rodada registrada para aquele head: `APPROVED` só com aprovação registrada, e `NOT APPROVED` numa reprovação;
  - depois de o dono aprovar o cartão, o Gate 3 é gravado com `python bin/gates.py gate2 --tarefa <T> --aprovador dono --citacao "<resposta literal do dono>" --issue <N> --pr <PR> --sha <head>`.
  Foi assim no PR #1305.
- Rótulo (DUET-03): quem atribui a tarefa é o dono, com o rótulo `duet` ou `local` na issue, posto por ele ou por uma sessão a pedido dele, antes de a tarefa começar.
  - Issue sem rótulo é da sessão local, como as que a noite cria. O Duet só pega issue com `duet`.
  - Issue com o rótulo do outro não se pega, e trocar o rótulo é decisão do dono.
  - Limite: o `tomar` da noite não consulta o rótulo (noite.md). Uma issue `duet` ligada a uma tarefa `livre` ainda pode ser tomada à noite.

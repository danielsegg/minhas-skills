# Como usar a skill `software-task-generator`

Use este guia quando quiser converter um pedido de software em um item conciso, pronto para Jira ou outro rastreador. As regras completas estão em [`SKILL.md`](SKILL.md).

## Acione quando

- precisar redigir uma tarefa com critérios de aceite claros;
- quiser decompor uma iniciativa grande em entregas independentes;
- a tarefa precisa refletir o comportamento atual e as convenções do repositório.

## Peça assim

> Transforme este pedido em uma tarefa Jira concisa, em português. Inspecione apenas o contexto relevante do repositório. Inclua critérios de aceite verificáveis e não implemente nada.

Para escopo amplo:

> Avalie se este escopo precisa de um Epic. Se precisar, proponha tarefas filhas independentes por resultado de usuário, na ordem de entrega. Não invente requisitos, datas ou estimativas.

## O que a skill produz

Para uma tarefa delimitada, usa título, contexto e resultado esperado, regras/limites quando relevantes, critérios de aceite (normalmente 2–5) e notas técnicas apenas quando forem úteis e verificadas.

Para uma iniciativa ampla, cria um Epic e tarefas filhas. Divide por resultado ou capacidade coesa, não por arquivo, camada técnica ou tipo de teste.

## Como ela se diferencia de `neurodivergent-task-writer`

Use esta skill para tarefas fundamentadas no repositório e nos requisitos, priorizando escopo mínimo e fidelidade. Use `neurodivergent-task-writer` quando também quiser formato de baixa fricção: primeira ação explícita, leitura rápida e dependências fáceis de acompanhar.

## Limites

- A skill redige o item; não modifica código nem publica em rastreador externo.
- Não transforma sugestões técnicas ou observações do repositório em requisitos sem base no pedido.
- Não adiciona estimativas, responsáveis, prioridades ou datas sem solicitação.

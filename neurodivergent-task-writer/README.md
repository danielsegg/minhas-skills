# Como usar a skill `neurodivergent-task-writer`

Use este guia quando quiser transformar uma solicitação de software em uma tarefa fácil de entender, começar e concluir. As regras completas estão em [`SKILL.md`](SKILL.md).

## Acione quando

- um pedido estiver amplo ou difícil de transformar em próximos passos;
- precisar de um item claro para Jira ou outro rastreador;
- quiser critérios objetivos para saber quando uma tarefa terminou;
- uma iniciativa precisar ser dividida em um Epic e tarefas menores.

## Peça assim

> Transforme este pedido em uma tarefa curta em português. Deixe claro o resultado, a primeira ação e como verificar que terminou. Use o formato do nosso Jira: [modelo].

Para uma iniciativa ampla:

> Decomponha esta iniciativa em um Epic e tarefas pequenas, cada uma com um resultado verificável e dependências explícitas. Não inclua estimativas nem responsáveis.

## O que a skill produz

Para uma tarefa única, o padrão inclui título com ação e resultado, motivo breve, 2–5 critérios observáveis, limites quando necessários e referências úteis.

Para escopo amplo, produz um Epic e normalmente 3–7 tarefas filhas, menores e ordenadas conforme dependências reais. Cada item deve ser entendível sem reler todo o Epic.

## Antes de pedir

- Cole a solicitação original e preserve termos importantes.
- Informe o formato do rastreador, se houver um modelo.
- Acrescente restrições e critérios de aceite já acordados.
- Diga se espera apenas o rascunho ou publicação no rastreador; a skill só redige, salvo pedido e ferramenta apropriados.

## Limites

- É uma escrita orientada à acessibilidade, não um diagnóstico nem uma suposição sobre as capacidades de alguém.
- Não inventa requisitos, endpoints, estimativas, prazos, responsáveis ou prioridades.
- Não implementa o trabalho nem atualiza o rastreador automaticamente.
- Use `software-task-generator` quando o foco for decomposição técnica fundamentada no repositório e fidelidade estrita aos requisitos, sem pedir especificamente o estilo de baixa fricção desta skill.

# Como usar a skill `sdd-spec-writer`

Use este guia para pedir uma especificação executável antes de implementar uma mudança. As regras completas estão em [`SKILL.md`](SKILL.md).

## Acione quando

- quiser definir um contrato de implementação para uma feature ou mudança;
- um agente ou desenvolvedor precisa de requisitos precisos antes de codar;
- a tarefa envolve comportamento, dados, integrações, arquivos e validação que precisam ser alinhados.

## Peça assim

> Escreva uma especificação SDD para [resultado]. Analise o repositório, siga suas instruções e convenções, registre as evidências e use os critérios de aceite já combinados. Não implemente a mudança.

Se já houver uma especificação:

> Atualize `tasks/nome.spec.md` com esta decisão [decisão]. Preserve o caminho e confira a implementação e documentação relevantes antes de alterar o contrato.

## Como a skill trabalha

1. Localiza a raiz do projeto e as instruções aplicáveis.
2. Lê documentação relevante e rastreia o fluxo de código, testes e convenções afetadas.
3. Redige um contrato com objetivo, contexto, entradas, saídas, efeitos colaterais, erros, arquivos, testes, critérios de aceite e comandos de verificação.
4. Registra perguntas em aberto quando uma decisão importante não puder ser deduzida com segurança.

## Onde o arquivo é salvo

- Se a raiz do projeto já tiver `tasks/`, a nova especificação vai para `tasks/<nome>.spec.md`.
- Se não tiver, vai direto à raiz como `<nome>.spec.md`.
- Uma especificação existente é atualizada no caminho atual.
- A skill não cria `tasks/` só para guardar a especificação.

## Para obter um bom contrato

- Descreva o resultado para o usuário e os limites conhecidos.
- Forneça requisitos e decisões já aprovados.
- Indique integrações, regras de negócio ou restrições não visíveis no código.
- Peça para não implementar enquanto estiver definindo ou revisando o contrato.

## Limites

- A especificação deve se apoiar em evidências do repositório; a skill não deve inventar caminhos, símbolos, regras ou comandos.
- Uma decisão crítica em aberto deve aparecer como pergunta, em vez de ser escolhida silenciosamente.
- A skill entrega um contrato de implementação, não o código da feature.

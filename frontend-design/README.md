# Como usar a skill `frontend-design`

Este guia mostra como pedir uma interface com direção visual própria, em vez do visual genérico de IA. Assume que você já sabe o que quer construir. As regras completas estão em [`SKILL.md`](SKILL.md).

Para sistema de design completo, veja [`frontend-design-deslop`](../frontend-design-deslop/README.md). Para site institucional com verificação automática, veja [`design-taste-frontend`](../design-taste-frontend/README.md).

## Antes de começar

Tenha à mão:

- o que o produto é, quem usa e qual é a ação principal;
- marca, referências ou restrições (cores, fontes), se existirem. O briefing sempre vence os padrões da skill;
- o conteúdo real, se houver. Texto genérico deixa o design genérico.

## Criar uma interface nova

1. Peça:

   > Crie [página/componente] para [produto e público]. Use a skill `frontend-design` e proponha o plano de design (paleta, tipografia, layout) antes de codar.

2. Leia o plano que a skill apresenta: 4–6 cores nomeadas, tipografia, conceito de layout em ASCII e princípios.
3. Aprove ou ajuste o plano. A skill revisa o plano contra o briefing e informa o que trocou por soar genérico.
4. Receba o código.

Resultado esperado: uma interface com uma única "coisa memorável", responsiva, com foco visível, contraste adequado e `prefers-reduced-motion` respeitado.

## Reformular uma interface existente

1. Peça:

   > Reformule `[arquivo]` com a skill `frontend-design`. Está com cara de template; quero uma direção visual específica para este produto.

2. Siga os passos 2 a 4 acima.

## Revisar o texto da interface

Peça para a skill revisar os textos de botões, erros e estados vazios. Ela aplica estas regras: o botão diz o que acontece ("Salvar alterações", não "Enviar"), o erro explica o problema e a saída, e a mesma ação mantém o mesmo nome em todo o fluxo.

## Limites

- Não escreve copy de marketing além do necessário para a interface.
- Não tem scripts de verificação; a qualidade depende da autocrítica durante a execução. Peça screenshots de revisão se o ambiente permitir.
- Licença: [`LICENSE.txt`](LICENSE.txt).

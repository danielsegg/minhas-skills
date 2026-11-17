# Como usar a skill `code-review-checklist`

Use este guia quando quiser que o Codex revise uma mudança e aponte defeitos ou riscos. As regras completas da revisão estão em [`SKILL.md`](SKILL.md).

## Acione quando

- quiser revisar um diff, commit, branch ou Pull Request;
- precisar avaliar regressões, segurança, desempenho, testes ou manutenção;
- quiser critérios de aprovação para uma mudança, especialmente em PHP, CakePHP ou aplicações web.

## Peça assim

> Revise as alterações desta branch em relação a `main`. Procure defeitos e regressões, ordene os achados por severidade e cite arquivo e linha. Não corrija o código.

Também pode delimitar a revisão:

> Revise somente o fluxo de autorização e persistência deste diff. Confirme os achados no código relacionado e informe qualquer limitação da análise.

## Como a revisão funciona

1. O Codex lê as instruções do projeto e identifica o objetivo e o escopo da mudança.
2. Inspeciona o diff e o código relacionado para confirmar o comportamento.
3. Avalia somente os riscos relevantes ao contexto, incluindo funcionalidade, segurança, dados, desempenho, manutenção e testes.
4. Apresenta achados concretos em ordem de severidade, com evidência, impacto e recomendação.

## O que esperar

Por padrão, a revisão é somente leitura. Um achado deve descrever um cenário reproduzível ou uma evidência clara; hipóteses são identificadas como incertezas. Se não houver achados, o Codex deve dizer isso e registrar limitações e verificações executadas.

Para cada problema, espere título, severidade, caminho e linha, evidência, impacto e recomendação. A revisão não corrige os problemas automaticamente.

## Antes de enviar o pedido

- Informe a branch ou o intervalo de commits que deve ser revisado.
- Inclua a issue ou os critérios esperados se a correção depender deles.
- Diga se quer foco em alguma área específica.
- Peça uma correção separadamente se também quiser implementação.

## Limites

- Não use esta skill para pedir uma implementação; ela serve para avaliar mudanças.
- Não conclua que uma falha existe apenas porque um trecho parece suspeito: o Codex deve verificar camadas relacionadas e possíveis mitigações.
- Testes e comandos locais podem ser executados quando forem seguros e pertinentes, mas os resultados devem ser relatados com precisão.
- Em projetos PHP/CakePHP, a skill considera as versões, convenções e ferramentas reais do repositório.

# Como usar a skill `security-best-practices`

Use este guia quando o pedido for explicitamente sobre segurança. As regras completas e as referências estão em [`SKILL.md`](SKILL.md).

## Acione quando

- pedir uma revisão de segurança ou análise de vulnerabilidades;
- quiser implementar uma proteção segura por padrão;
- precisar de orientação ou correção ligada a um risco de segurança;
- solicitar análise de ameaças, superfícies de ataque ou controles.

Não é a skill para toda revisão de código ou depuração. Diga claramente que a questão é de segurança.

## Peça assim

Revisão:

> Faça uma revisão de segurança do fluxo de login deste projeto. Leia as instruções e referências aplicáveis, rastreie a autenticação e autorização até os pontos de acesso e relate evidências e limitações. Não altere arquivos.

Implementação:

> Implemente proteção contra [risco] neste endpoint. Siga os mecanismos de segurança existentes, cubra as falhas relevantes com testes e explique o impacto da mudança.

Orientação focada:

> Avalie se este fluxo está vulnerável a [risco]. Responda apenas sobre esse fluxo e diferencie fatos, inferências e recomendações.

## Escolha o modo

- **Implementação segura:** aplica mecanismos existentes e testa invariantes de segurança afetados.
- **Orientação específica:** responde à pergunta sem transformar o pedido em uma auditoria completa.
- **Revisão/relatório:** é somente leitura; apresenta achados confirmados separados de hipóteses e oportunidades de endurecimento.
- **Remediação:** altera código quando você pediu a correção e verifica a mudança.

## Antes de pedir

Informe o sistema e o fluxo em escopo, tecnologia, ambiente relevante, ativos ou dados sensíveis e o resultado esperado. Em uma revisão, delimite os caminhos ou componentes que quer cobrir.

Para aplicações web, a skill manda ler [`references/general-web-security.md`](references/general-web-security.md). Para revisão, relatório ou correção, leia também [`references/reporting-and-remediation.md`](references/reporting-and-remediation.md), além de referências específicas à stack.

## Limites

- Não peça scans, testes de exploração ou acesso a produção sem autorização explícita e alvo delimitado.
- Por padrão, revisão e análise são somente leitura; correção exige pedido explícito.
- Segredos e dados pessoais devem ser omitidos ou mascarados.
- Uma revisão não prova que o sistema está seguro; devem ser informadas lacunas de escopo e evidência.

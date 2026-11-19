# Como usar a skill `frontend-design-deslop`

Este guia mostra como projetar uma interface com um sistema de design documentado em `DESIGN.md`, evitando o visual "feito por IA". Serve para landing pages, SaaS, dashboards, e-commerce, portfólios, decks e documentação. As regras completas estão em [`SKILL.md`](SKILL.md); o detalhe de cada tema está em [`references/`](references/).

Origem: skill de terceiros (autor `samber`, licença MIT, versão 1.2.2), copiada de `~/.claude/skills`.

Para uma direção visual rápida, veja [`frontend-design`](../frontend-design/README.md). Para site institucional com verificação automática, veja [`design-taste-frontend`](../design-taste-frontend/README.md).

## Antes de começar

Tenha à mão:

- o tipo de artefato (landing, dashboard, e-commerce…), o público e a ação principal;
- marca, referências e restrições técnicas (stack, bibliotecas);
- se dark mode está no escopo.

## Projetar uma interface nova

1. Peça:

   > Desenhe uma interface para [produto] usando a skill `frontend-design-deslop`.

2. Responda às perguntas de descoberta. A skill faz poucas, uma por vez, com 2–4 opções. Elas fecham o tipo de artefato, o posicionamento e 3–5 adjetivos de marca.
3. Aprove o sistema proposto: estética, tipografia, cores em OKLCH, tabela de tokens e o "movimento-assinatura".
4. Receba o código e o `DESIGN.md` gravado na raiz do projeto.

Resultado esperado: interface construída sobre tokens, com todos os estados dos componentes, acessibilidade WCAG 2.2 AA e uma auditoria registrada no `DESIGN.md`.

## Reformular algo que parece genérico

> Esta tela está com cara de template. Use `frontend-design-deslop` para dar personalidade sem perder usabilidade.

Siga os passos 2 a 4 acima.

## Continuar um projeto que já tem `DESIGN.md`

> Atualize o `DESIGN.md` com [decisão] e aplique ao componente `[nome]`.

A skill lê o arquivo, respeita os tokens e pula as perguntas já respondidas.

## Quando o briefing é muito comum

Para mais um dashboard ou mais uma landing de SaaS, peça que a skill amplie a pesquisa de referências além da categoria do produto. O motivo está em [`references/divergence.md`](references/divergence.md).

## Limites

- Não é para escrever copy de marketing.
- O processo é longo. Para um ajuste pequeno, peça só a parte necessária ou use `frontend-design`.
- Pode pesquisar na web (WebSearch/WebFetch) para buscar referências; avise se não quiser.
- Verifique a licença de qualquer componente dos catálogos ([`references/catalogs.md`](references/catalogs.md)) antes de copiar código.
- A pasta `evals/` tem casos de teste da skill e não é usada na execução normal.

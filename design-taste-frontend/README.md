# Como usar a skill `design-taste-frontend`

Este guia mostra como construir um site institucional profissional (nível figma.com e x.ai) com o kit da skill e a verificação automática no navegador. As regras completas estão em [`SKILL.md`](SKILL.md); o detalhe de cada tema está em [`references/`](references/).

Origem: skill de terceiros ("tasteskill" 2.5.1), copiada de `~/.claude/skills`. Pesa cerca de 40 MB por causa das fotos, ícones, objetos e cenas em `assets/`.

Para apps e dashboards, veja [`frontend-design-deslop`](../frontend-design-deslop/README.md). Para uma direção visual rápida, veja [`frontend-design`](../frontend-design/README.md).

## Antes de começar

- Node 22 ou superior.
- Chrome, Edge ou Chromium instalado (os scripts abrem um Chrome headless). ffmpeg é opcional.
- Uma pasta de projeto própria: a skill cria `.taste-skill/` nela (histórico, exceções e nomes pesquisados).
- O que é vendido, quem compra e a ação principal (ex.: "Reservar mesa").
- O material real que você tem: logo, telas, fotos, preços, endereço, horários, cores da marca. O que faltar vira fato marcado como assumido (`data-assumed`) ou foto de substituição.

## Criar um site novo

1. Peça:

   > Crie o site de [negócio] usando a skill `design-taste-frontend`. Ação principal: [ação]. Material que tenho: [logo, fotos, endereço, preços].

2. Aguarde a skill classificar o tipo de negócio (software, jogo, hardware, produto, serviço ou lugar), escrever o texto e planejar a página em telas.
3. Aguarde a construção e as verificações. Os scripts rodam em primeiro plano, um por vez, e podem levar minutos.
4. Leia o relatório final.

Resultado esperado: uma página que termina com `GATE: PASS` ou `GATE: OPEN`, mais um relatório com exceções, falhas em aberto, fatos assumidos e o que você ainda precisa fornecer (fotos, arte, domínio).

## Redesenhar um projeto existente

> Redesenhe a home deste projeto com `design-taste-frontend`, mantendo a stack atual.

A skill constrói na stack do projeto (React, Next.js, Vue, Svelte, Astro, Tailwind) e copia o kit para a pasta pública (`public/assets`).

## Usar as cores da marca

Informe as cores no pedido. Elas entram no lugar da paleta sorteada pela skill.

## Encerrar sem passar no portão

Se o hook de parada bloquear a resposta e você quiser entregar a página como está, diga "entregue como está". A skill roda `gate.mjs --done "<o que você disse>"` e reporta os FAILs em aberto.

O hook `Stop` do `SKILL.md` só age quando existe um build armado (`.taste-skill/build.json`); fora disso, sai sem efeito.

## O que esperar no resultado

- Sem legenda sob imagens; créditos numa única linha no rodapé.
- Fotos reais ou de substituição (listadas no relatório) e ícones reais coloridos.
- Efeitos de shader e cenas só em páginas de tecnologia, IA, dev tools, jogos e fintech. Café, padaria, loja e hotel recebem fotografia.
- Animação de entrada no hero e um ou dois "momentos" por página.
- Sem violeta ou lavanda no design próprio.
- Contatos em domínio `.example`; endereços só com rua e bairro.

O conjunto completo de regras está em [`SKILL.md`](SKILL.md), seção "House rules".

## Limites

- Foco em sites de empresa; não serve para dashboards ou apps internos.
- Nunca edite `assets/` ou `scripts/` para passar numa verificação. Exceções vão em `.taste-skill/waivers.json`, com o motivo.
- As fotos de substituição são provisórias; o cliente precisa fornecer as reais.
- Não copia código, texto, imagens ou efeito de sites de referência.

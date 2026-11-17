# Como usar a skill `git-pr`

Use este guia para resumir as mudanças de uma branch em um Pull Request ou para pedir a criação do PR. As regras completas estão em [`SKILL.md`](SKILL.md).

## Acione quando

- precisar de título e descrição para um PR;
- quiser resumir commits exclusivos de uma branch;
- pedir explicitamente para abrir um PR com `gh`, `glab` ou ferramenta equivalente.

## Peça assim

Preparar apenas o texto:

> Analise esta branch em relação a `main` e escreva o título e o corpo do PR no modelo do repositório. Não abra o PR.

Criar o PR:

> Crie um PR desta branch para `main`. Analise os commits da branch, use o modelo do repositório e informe o link criado.

## O que a skill faz

1. Verifica branch, estado do working tree e provável branch base.
2. Resume os commits e o diff que pertencem à branch.
3. Produz título e corpo em português, com descrição, tipo de mudança, arquivos, como testar e checklist.
4. Se você pedir para criar o PR, usa a ferramenta disponível e informa a URL retornada.

O texto é factual: não afirma que testes foram executados sem evidência. Quando não for possível identificar testes, inclui uma etapa prática de revisão manual.

## Antes de pedir

- Informe a branch base e o destino se não forem óbvios.
- Explique o objetivo ou a issue relacionada.
- Diga se quer apenas o texto ou se quer abrir o PR.
- Confirme que as alterações não commitadas que devem entrar no PR fazem parte do escopo.

## Limites

- A skill não cria um PR sem pedido explícito.
- Ela não deve incluir alterações locais não relacionadas.
- Para criar o PR, a branch precisa estar publicada e a CLI correspondente precisa estar configurada; o push só é feito quando o fluxo solicitado o autoriza.

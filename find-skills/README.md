# Como usar a skill `find-skills`

Este guia explica como pedir ao Codex para localizar e avaliar skills disponíveis no ecossistema Agent Skills. As instruções da skill ficam em [`SKILL.md`](SKILL.md); este documento é um guia de consulta para você.

## Para que serve

A `find-skills` ajuda a descobrir skills que podem ampliar as capacidades do agente. Ela orienta o Codex a:

1. Entender a tarefa para identificar palavras-chave úteis.
2. Procurar opções no catálogo `skills.sh` ou com `npx skills find`.
3. Examinar a origem e a documentação das candidatas.
4. Resumir as opções e apresentar o comando de instalação.

Ela não instala uma skill automaticamente só por ser acionada. Peça a instalação explicitamente quando quiser prosseguir.

## Quando usar

Peça ajuda à skill quando quiser:

- descobrir se existe uma skill para uma tarefa;
- comparar skills que atendem a uma necessidade;
- encontrar uma skill por domínio, como documentação, testes ou design;
- obter o comando para instalar uma skill que você escolheu.

Exemplos de pedidos:

- “Encontre uma skill para escrever documentação técnica.”
- “Existe uma skill que ajude a revisar código PHP?”
- “Compare estas skills para criar tutoriais.”
- “Encontre uma skill de testes para Playwright e mostre a origem e o comando de instalação.”

## Fluxo de busca

1. **Descreva o resultado desejado.** Inclua a tarefa, a tecnologia e o público quando isso ajudar a busca.
2. **Peça opções e evidências.** Solicite o nome da skill, o que ela faz, o repositório de origem e o link para a documentação.
3. **Avalie cada candidata.** Leia o `SKILL.md` e arquivos auxiliares, confira compatibilidade e observe o estado do repositório.
4. **Decida se quer instalar.** Só então peça a instalação ou execute o comando apresentado.

Comando de busca documentado pela skill:

```bash
npx skills find <termos da busca>
```

Exemplo:

```bash
npx skills find technical documentation tutorial
```

O CLI também oferece comandos para adicionar e atualizar skills:

```bash
npx skills add <proprietario/repositorio@skill>
npx skills update
```

Confirme a sintaxe e as opções atuais com `npx skills --help`, pois o CLI pode mudar.

## Como avaliar os resultados

A skill sugere considerar instalações, reputação da origem e estrelas do GitHub. Use esses sinais para priorizar o que investigar, não como prova de qualidade ou segurança. Antes de instalar:

- leia o `SKILL.md` completo e os arquivos que ele referencia;
- confira se a skill pede ações, comandos, acessos ou permissões inesperados;
- verifique se as instruções são compatíveis com o seu agente e sua necessidade;
- confira a atividade, licença e autoria do repositório;
- instale somente a opção que você escolheu.

Popularidade não equivale a auditoria de segurança. A própria página da skill recomenda não escolher uma opção apenas pelos resultados da busca.

## Exemplo de pedido completo

> Procure skills para criar tutoriais técnicos para iniciantes. Compare até três opções, leia as instruções originais, informe a origem, os sinais de manutenção e as limitações, e mostre o comando para instalar. Não instale ainda.

## Limitações

- A qualidade dos resultados depende dos termos de busca e do estado do catálogo.
- A contagem de instalações e as estrelas podem mudar e não garantem que a skill seja confiável.
- Skills são conteúdo de terceiros: revise suas instruções antes de instalar ou seguir comandos sugeridos por elas.
- Se não houver uma opção adequada, o agente ainda pode ajudar com suas capacidades gerais ou orientar a criação de uma skill própria.

# Como usar a skill `documentation`

Este guia mostra como pedir ao Codex para criar, revisar ou reorganizar documentação técnica. As regras que orientam o agente estão em [`SKILL.md`](SKILL.md); este arquivo é o guia prático para consultar a skill.

## Para que serve

A skill organiza a documentação pelo framework Diátaxis, separando quatro tipos de conteúdo conforme a necessidade do leitor:

| Tipo | Necessidade do leitor | Exemplo de pedido |
| --- | --- | --- |
| Tutorial | Aprender fazendo pela primeira vez | “Ensine uma pessoa iniciante a criar seu primeiro endpoint.” |
| Guia prático | Resolver uma tarefa específica | “Mostre como configurar autenticação JWT neste projeto.” |
| Referência | Consultar fatos e opções | “Documente os parâmetros desta API, seus tipos e valores padrão.” |
| Explicação | Entender conceitos e decisões | “Explique por que o projeto usa filas para processar tarefas.” |

A skill também orienta a manter cada documento focado em um único tipo e a validar se ele atende à necessidade do leitor.

## Como acionar

Peça diretamente o material que precisa. Inclua o tema, o público, o objetivo, o idioma e o local esperado para o arquivo. A skill instrui o agente a esclarecer contexto, público e objetivos antes de começar.

Exemplo de pedido geral:

> Analise a documentação deste projeto e identifique o que está faltando. O público são desenvolvedores que acabaram de entrar na equipe. Antes de alterar arquivos, proponha uma estrutura e confirme comigo.

Exemplo de tutorial:

> Crie um tutorial em português para uma pessoa iniciante que nunca usou esta API. Ao final, ela deve conseguir fazer uma requisição autenticada. Inclua pré-requisitos, passos numerados e um resultado verificável em cada etapa. Salve em `docs/tutorials/primeira-requisicao.md`.

Exemplo de guia prático:

> Escreva um guia para quem já conhece o projeto mostrando como executar as migrações localmente. Inclua os comandos, pressupostos e o resultado esperado. Salve em `docs/guides/migracoes-locais.md`.

Exemplo de referência:

> Documente os campos deste endpoint em formato de referência: nome, tipo, obrigatoriedade, valor padrão, descrição e exemplo. Use o contrato existente como fonte e salve em `docs/reference/endpoint.md`.

Exemplo de explicação:

> Explique como o sistema de cache funciona e por que foi escolhido. Use o código e as decisões registradas no repositório como fontes. Salve em `docs/explanations/cache.md`.

## O que fornecer para obter um bom resultado

Antes de pedir a escrita, informe ou aponte:

- **Público:** iniciante, usuário final, desenvolvedor experiente ou outro grupo;
- **objetivo:** o que a pessoa deve aprender, fazer, consultar ou entender;
- **fontes:** código, contratos, decisões arquiteturais ou documentação existente;
- **formato e idioma:** Markdown, português, inglês ou padrão do projeto;
- **destino:** caminho onde o documento deve ser criado;
- **limites:** conteúdo que deve ser preservado, escopo permitido e ações que exigem confirmação.

Se esses pontos não estiverem claros, a skill instrui o agente a perguntar antes de criar a documentação.

## Critérios de revisão

- **Tutorial:** uma pessoa iniciante consegue completar as etapas sem ajuda externa? Cada etapa produz um resultado observável?
- **Guia prático:** uma pessoa com conhecimento básico consegue concluir a tarefa sem desvios ou voltar atrás?
- **Referência:** é fácil localizar uma informação específica sem ler o documento inteiro?
- **Explicação:** o texto deixa claro por que o sistema funciona daquela forma, além de descrever o que ele faz?
- **Todos os tipos:** o documento permanece focado em uma finalidade, usa termos consistentes e aponta para documentos relacionados quando necessário?

## Limites

- A skill fornece padrões de escrita; ela não conhece automaticamente os fatos do projeto. Peça ao agente para ler fontes relevantes e não inventar detalhes.
- Informe o caminho de saída e o escopo antes de pedir mudanças em arquivos.
- Para documentação de uma skill específica, a fonte principal deve ser o `SKILL.md` dela e seus arquivos auxiliares. Peça para o agente separar o que está documentado do que for inferência.

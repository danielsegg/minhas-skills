# Como usar a skill `git-commit`

Use este guia para preparar uma mensagem de commit ou pedir ao Codex que faça o commit. As regras completas estão em [`SKILL.md`](SKILL.md).

## Acione quando

- quiser uma mensagem para mudanças staged ou unstaged;
- quiser revisar o diff antes do commit;
- pedir explicitamente para criar o commit.

## Peça assim

Só a mensagem:

> Analise as mudanças e sugira uma mensagem Conventional Commit em português. Não faça o commit.

Criar o commit:

> Revise as mudanças desta tarefa, prepare a mensagem Conventional Commit apropriada e faça o commit.

## O que a skill faz

1. Confere o estado do Git.
2. Usa o diff staged quando houver mudanças staged; caso contrário, examina as mudanças atuais.
3. Separa alterações relacionadas das que não pertencem ao pedido.
4. Sugere uma mensagem curta no formato `tipo(escopo): descrição`.
5. Só executa `git commit` se você pedir claramente para fazer o commit.

Tipos comuns: `feat` (funcionalidade), `fix` (correção), `docs` (documentação), `refactor` (reestruturação) e `chore` (tarefa geral).

## Antes de pedir

- Diga se quer apenas a mensagem ou também o commit.
- Explique quais mudanças pertencem à tarefa se houver trabalho misturado.
- Não peça para incluir arquivos não relacionados; a skill deve evitar isso.

## Limites

- Gerar uma mensagem não é autorização para executar o commit.
- A skill não deve descartar, normalizar ou incluir mudanças alheias à tarefa.
- Ela não faz push por padrão; peça o push separadamente se quiser publicar o commit.

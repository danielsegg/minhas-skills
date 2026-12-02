---
name: git-commit
description: Analyze Git changes and produce or execute clear Conventional Commit messages in Brazilian Portuguese. Use when the user asks Codex to generate a commit message, write a commit, create a commit, commit staged or unstaged changes, review the current Git diff for a commit, or similar Git commit workflow requests.
---

# Git Commit

Use this skill to inspect repository changes and create concise, accurate commit messages following Conventional Commits in Brazilian Portuguese.

## Workflow

1. Determine the user's intent:
   - If the user asks only for a message, return the commit message and do not run `git commit`.
   - If the user says "Faça o commit" or uses any action verb (e.g., make, create, do, commit), inspect changes, stage only appropriate files when needed, then execute `git commit` rather than only displaying the message.
   - If intent is ambiguous, provide the message only.
2. Inspect repository state with `git status --short`.
3. Prefer staged changes for the commit message:
   - Use `git diff --cached` when staged changes exist.
   - Use `git diff` when nothing is staged and the user asked for a message for current changes.
4. Read relevant files when the diff alone does not explain the purpose.
5. Do not revert, delete, normalize, or stage unrelated user changes.
6. Evaluate whether to split into smaller, atomic commits:
   - **Single commit**: Keep a single commit when changes are cohesive (one context/goal) and small (up to 5 files or a single well-defined scope).
   - **Split into smaller groups**: Split into multiple cohesive commits when there are many changed files (e.g., more than 5 files) spanning different responsibilities, or when distinct types/contexts are mixed (e.g., `feat` + `fix`, `refactor` + `feat`, product code + `docs`/`chore`, or independent modules).
   - **Grouping rules**:
     - Group files by logical responsibility (same type and scope, such as migrations/models, business logic, views/assets, tests, or documentation).
     - Order groups by logical dependency (e.g., schema/database or `refactor` before the `feat` that depends on it).
     - Avoid over-fragmenting (one file per commit without a clear reason) or overly broad groups.
     - If a single file mixes unrelated contexts, suggest splitting hunks with `git add -p <file>`.
   - When executing commits, unstage/restage files (`git restore --staged` / `git add`) as needed to commit each group separately in order; when only suggesting messages, provide one message per group.
7. Before committing, verify the final staged diff with `git diff --cached --stat` and, when useful, `git diff --cached`.

## Message Format

Use Conventional Commits:

```text
<tipo>(<escopo>): <descrição curta>
```

Allowed types:

- `feat`: nova funcionalidade
- `fix`: correcao de bug
- `docs`: documentacao
- `style`: formatacao que nao altera comportamento
- `refactor`: alteracao de codigo sem corrigir bug nem adicionar funcionalidade
- `perf`: melhoria de desempenho
- `test`: testes novos ou corrigidos
- `build`: build, empacotamento ou dependencias externas
- `ci`: configuracao de CI/CD
- `chore`: tarefas gerais sem alteracao de codigo de produto ou testes

Use a scope when it is clear from the changed area, for example `feat(auth): ...`, `fix(api): ...`, or `docs(readme): ...`.

## Language And Style

- Write subject, body, and footer in Brazilian Portuguese.
- Keep the subject at 72 characters or fewer.
- Start the subject description with a lowercase letter after the colon.
- Do not end the subject with a period.
- Prefer an imperative, direct description of the change.
- Use ASCII unless the repository or user specifically calls for accents.
- Add a body only when the change is complex, spans multiple areas, or needs rationale.
- Add a footer with `BREAKING CHANGE:` when the diff introduces an incompatible change.

## Output

When generating only the message for a single commit, return it in a fenced code block:

```text
feat(escopo): descreve a mudanca
```

When splitting into smaller groups (message-only), list the numbered groups in recommended order, include the files (or `git add` command) for each group, and provide each commit message in a fenced code block.

When making the commit, run a non-interactive command such as:

```bash
git commit -m "tipo(escopo): descricao"
```

For messages with a body or footer, use multiple `-m` arguments.

After committing, report the commit hash and subject from `git log -1 --oneline`.

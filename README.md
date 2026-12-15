# Skills do Copilot

Este repositório reúne skills reutilizáveis para o GitHub Copilot CLI.

## `git-ptbr-workflow`

Skill agnóstica de provedor e interface para criar, revisar e refatorar commits; sincronizar branches; fazer merge, push e pull requests ou merge requests. Suas mensagens seguem Conventional Commits 1.0.0, com escopo obrigatório, descrição em PT-BR terminada em ponto e sem `Co-authored-by`.

Estrutura: `.github/skills/git-ptbr-workflow/SKILL.md`.

Para instalá-la em um projeto com o Copilot CLI:

```text
copilot skill add --project .github/skills/git-ptbr-workflow/SKILL.md
```

Também pode ser invocada diretamente com `/git-ptbr-workflow`; sua descrição permite seleção automática para tarefas compatíveis.

## Branches

- `main` é a branch padrão e protegida; alterações entram por pull request ou merge request.
- `dev` é a branch de integração e não tem proteção de branch.

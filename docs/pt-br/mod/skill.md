---
url: /pt-br/mod/skill.md
---
# x skill

Gerenciar as Skills de agentes para aprimorar a execução de tarefas do LLM.



Skills são capacidades reutilizáveis que ampliam os recursos do LLM para tarefas específicas.

Este módulo permite explorar, adicionar, remover e gerenciar skills para vários agentes de IA.


::: tip Início rápido:
1. Execute 'x skill lr' para ver todas as skills disponíveis
2. Execute 'x skill ls' para ver as skills ativadas no projeto atual
3. Execute 'x skill suggest' para obter as skills recomendadas pela IA para o seu projeto
:::

::: tip Prefixos de origem das skills:
- clawhub/*        — Plataforma Clawhub
- x-mod/*          — Módulo integrado do x-cmd
- &lt;author&gt;/&lt;name&gt;  — Lista awesome, com cache automático (ex.: anthropics/pptx)
- URL do GitHub    — instalar diretamente do repositório
:::

::: tip x-mod/* representa um módulo integrado do x-cmd.
Use 'x &lt;mod&gt; --help' para a documentação.

Para mantê-lo entre sessões, anote-o no AGENTS.md.
:::

::: tip Diretórios de skills dos agentes (quando --agent é especificado):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     outros → .agents/skills/

Sem --agent, instala em .agents/skills/ e em .claude/skills/.

Escopo global: ~/.&lt;agent&gt;/skills/

Substitua com --skill-dir.
:::


## Exemplo

Exemplo: listar todas as skills disponíveis

```sh
x skill lr
```

Exemplo: listar as skills ativadas no projeto atual

```sh
x skill ls
```

Exemplo: aplicar automaticamente as skills recomendadas pela IA

```sh
x skill suggest --auto
```

Exemplo: adicionar a skill pptx

```sh
x skill add anthropics/pptx
```

Exemplo: adicionar a skill pptx somente para o agente claude-code

```sh
x skill add anthropics/pptx --agent claude
```

Exemplo: adicionar várias skills de um repositório do GitHub

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Exemplo: remover a skill skill-creator do projeto atual

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x skill ls-remote](/pt-br/mod/skill/ls-remote.md) | Listar todas as skills disponíveis do repositório remoto |
| [x skill ls](/pt-br/mod/skill/ls.md) | Listar as skills ativadas no projeto atual |
| [x skill info](/pt-br/mod/skill/info.md) | Exibir as informações de índice da skill especificada |
| [x skill cat](/pt-br/mod/skill/cat.md) | Exibir o conteúdo completo da skill especificada |
| [x skill which](/pt-br/mod/skill/which.md) | Exibir o caminho do arquivo da skill especificada |
| [x skill update](/pt-br/mod/skill/update.md) | Atualizar o índice de dados das skills |
| [x skill suggest](/pt-br/mod/skill/suggest.md) | Recomendar skills adequadas com base no contexto do projeto |
| [x skill dir](/pt-br/mod/skill/dir.md) | Resumir e listar os diretórios de skills especificados |
| [x skill add](/pt-br/mod/skill/add.md) | Adicionar a skill ao projeto atual (instalada por padrão em .agents/skills/ e .claude/skills/) |
| [x skill rm](/pt-br/mod/skill/rm.md) | Remover a skill do projeto atual |

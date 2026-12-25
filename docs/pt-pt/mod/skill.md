---
url: /pt-pt/mod/skill.md
---
# x skill

Gerir as Skills de agentes para melhorar a execução de tarefas do LLM.



Skills são capacidades reutilizáveis que ampliam os recursos do LLM para tarefas específicas.

Este módulo permite explorar, adicionar, remover e gerir skills para vários agentes de IA.


::: tip Início rápido:
1. Executa 'x skill lr' para ver todas as skills disponíveis
2. Executa 'x skill ls' para ver as skills ativadas no projeto atual
3. Executa 'x skill suggest' para obter as skills recomendadas pela IA para o teu projeto
:::

::: tip Prefixos de origem das skills:
- clawhub/*        — Plataforma Clawhub
- x-mod/*          — Módulo integrado do x-cmd
- &lt;author&gt;/&lt;name&gt;  — Lista awesome, com cache automática (ex.: anthropics/pptx)
- URL do GitHub    — instalar diretamente a partir do repositório
:::

::: tip x-mod/* representa um módulo integrado do x-cmd.
Usa 'x &lt;mod&gt; --help' para ver a documentação.

Para o manteres entre sessões, anota-o no AGENTS.md.
:::

::: tip Diretórios de skills dos agentes (quando --agent é especificado):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     outros → .agents/skills/

Sem --agent, instala em .agents/skills/ e em .claude/skills/.

Âmbito global: ~/.&lt;agent&gt;/skills/

Substitui com --skill-dir.
:::


## Exemplos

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

Exemplo: adicionar a skill pptx apenas para o agente claude-code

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x skill ls-remote](/pt-pt/mod/skill/ls-remote.md) | Listar todas as skills disponíveis do repositório remoto |
| [x skill ls](/pt-pt/mod/skill/ls.md) | Listar as skills ativadas no projeto atual |
| [x skill info](/pt-pt/mod/skill/info.md) | Apresentar as informações de índice da skill especificada |
| [x skill cat](/pt-pt/mod/skill/cat.md) | Apresentar o conteúdo completo da skill especificada |
| [x skill which](/pt-pt/mod/skill/which.md) | Apresentar o caminho do ficheiro da skill especificada |
| [x skill update](/pt-pt/mod/skill/update.md) | Atualizar o índice de dados das skills |
| [x skill suggest](/pt-pt/mod/skill/suggest.md) | Recomendar skills adequadas com base no contexto do projeto |
| [x skill dir](/pt-pt/mod/skill/dir.md) | Resumir e listar os diretórios de skills especificados |
| [x skill add](/pt-pt/mod/skill/add.md) | Adicionar a skill ao projeto atual (instalada por defeito em .agents/skills/ e .claude/skills/) |
| [x skill rm](/pt-pt/mod/skill/rm.md) | Remover a skill do projeto atual |

---
url: /pt-br/mod/skill/add.md
---
# x skill add

Adicionar a skill ao projeto atual (instalada por padrão em .agents/skills/ e .claude/skills/)


::: tip Por padrão, instala em .agents/skills/ e em .claude/skills/.
Use --agent para limitar a instalação ao diretório de um agente específico.
:::

::: tip Ao adicionar skills com o prefixo clawhub/, o sistema seleciona automaticamente uma fonte de dados com base no seu ambiente de rede.
Usuários na China usam o espelho da ByteDance/Volcano Engine (cn.clawhub-mirror.com) para melhorar a acessibilidade;

usuários internacionais usam a plataforma oficial do OpenCLAW (clawhub.ai).

Consulte: https://cn.clawhub-mirror.com/about ou https://clawhub.ai/about
:::


## Exemplo

Exemplo: adicionar a skill pptx (instalada por padrão em .agents/skills/ e .claude/skills/)

```sh
x skill add anthropics/pptx
```

Exemplo: adicionar a skill pptx somente para o agente claude-code

```sh
x skill add anthropics/pptx --agent claude
```

Exemplo: adicionar a skill self-improving-agent do Clawhub

```sh
x skill add clawhub/self-improving-agent
```

Exemplo: adicionar várias skills de um repositório do GitHub

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Exemplo: adicionar uma skill do GitHub, ignorar o cache

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Uso

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Origem da skill (skills ou URL do GitHub) |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--skill-dir` |  | Especificar o diretório de skills |
| `--agent`, `-a` |  | Especificar o tipo de agente de IA (limita a instalação somente ao diretório desse agente) |
| `--skill`, `-s` |  | Especificar o nome da skill a adicionar |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--project`, `-p` | Instalar no escopo do projeto |
| `--global`, `-g` | Instalar no escopo global |
| `--no-cache` | Ignorar o cache, forçar o download novamente |

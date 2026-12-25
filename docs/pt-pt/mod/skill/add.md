---
url: /pt-pt/mod/skill/add.md
---
# x skill add

Adicionar a skill ao projeto atual (instalada por defeito em .agents/skills/ e .claude/skills/)


::: tip Por defeito, instala em .agents/skills/ e em .claude/skills/.
Usa --agent para limitar a instalação ao diretório de um agente específico.
:::

::: tip Ao adicionar skills com o prefixo clawhub/, o sistema seleciona automaticamente uma fonte de dados com base no teu ambiente de rede.
Os utilizadores na China usam o mirror da ByteDance/Volcano Engine (cn.clawhub-mirror.com) para melhorar a acessibilidade;

os utilizadores internacionais usam a plataforma oficial do OpenCLAW (clawhub.ai).

Consulta: https://cn.clawhub-mirror.com/about ou https://clawhub.ai/about
:::


## Exemplos

Exemplo: adicionar a skill pptx (instalada por defeito em .agents/skills/ e .claude/skills/)

```sh
x skill add anthropics/pptx
```

Exemplo: adicionar a skill pptx apenas para o agente claude-code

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

Exemplo: adicionar uma skill do GitHub, ignorar a cache

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Utilização

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Origem da skill (skills ou URL do GitHub) |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--skill-dir` |  | Especificar o diretório de skills |
| `--agent`, `-a` |  | Especificar o tipo de agente de IA (limita a instalação apenas ao diretório desse agente) |
| `--skill`, `-s` |  | Especificar o nome da skill a adicionar |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--project`, `-p` | Instalar no âmbito do projeto |
| `--global`, `-g` | Instalar no âmbito global |
| `--no-cache` | Ignorar a cache, forçar a descarregar novamente |

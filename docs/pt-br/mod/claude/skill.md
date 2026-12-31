---
url: /pt-br/mod/claude/skill.md
---
# x claude skill

Gerenciar as Skill do Claude

## Exemplo

Listar os modelos de skill disponíveis

```sh
x claude skill ll
```

Listar os skills nos diretórios de usuário e de projeto

```sh
x claude skill ls
```

Adicionar o skill docx da anthropics ao ambiente do projeto atual

```sh
x claude skill add anthropics/docx
```

Habilitar a habilidade docx do anthropics no ambiente global do usuário

```sh
x claude skill use anthropics/docx
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | Mostrar as informações de índice do Skill especificado |
| [x claude skill ll](#x-claude-skill-ll) | Listar os modelos de skill disponíveis |
| [x claude skill ls](#x-claude-skill-ls) | Listar todas as habilidades disponíveis nos escopos de usuário e de projeto |
| [x claude skill add](#x-claude-skill-add) | Adiciona uma skill ao usuário ou ao projeto |
| [x claude skill rm](#x-claude-skill-rm) | Remover um skill do usuário ou do projeto |
| [x claude skill use](#x-claude-skill-use) | Habilita a skill especificada no ambiente global do usuário, equivalente a add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | Desabilitar a Skill especificada no ambiente de usuário global, equivalente a rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | Gerar uma lista de skills recomendados com base nos arquivos de contexto do projeto atual. |


### x claude skill info

Mostrar as informações de índice do Skill especificado


- **Uso**:

```sh
x claude skill info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o ID do Skill |


### x claude skill ll

Listar os modelos de skill disponíveis


- **Uso**:

```sh
x claude skill ll
```

### x claude skill ls

Listar todas as habilidades disponíveis nos escopos de usuário e de projeto


- **Uso**:

```sh
x claude skill ls
```

### x claude skill add

Adiciona uma skill ao usuário ou ao projeto


- **Uso**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill a adicionar |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--global`, `-g` | Adicionar a Skill ao ambiente de usuário global |


### x claude skill rm

Remover um skill do usuário ou do projeto


- **Uso**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da habilidade a remover |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--global`, `-g` | Remover o skill do ambiente global do usuário |


### x claude skill use

Habilita a skill especificada no ambiente global do usuário, equivalente a add --global


- **Uso**:

```sh
x claude skill use <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill a adicionar |


### x claude skill unuse

Desabilitar a Skill especificada no ambiente de usuário global, equivalente a rm --global


- **Uso**:

```sh
x claude skill unuse <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da habilidade a remover |


### x claude skill suggest

Gerar uma lista de skills recomendados com base nos arquivos de contexto do projeto atual.


- **Uso**:

```sh
x claude skill suggest
```
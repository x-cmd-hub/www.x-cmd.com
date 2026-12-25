---
url: /pt-pt/mod/claude/skill.md
---
# x claude skill

Gerir as Skill do Claude

## Exemplos

Listar os modelos de skill disponíveis

```sh
x claude skill ll
```

Listar as skills nos diretórios de utilizador e de projeto

```sh
x claude skill ls
```

Adicionar a skill docx da anthropics ao ambiente do projeto atual

```sh
x claude skill add anthropics/docx
```

Ativar a skill docx da anthropics no ambiente global do utilizador

```sh
x claude skill use anthropics/docx
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | Mostrar as informações de índice da Skill especificada |
| [x claude skill ll](#x-claude-skill-ll) | Listar os modelos de skill disponíveis |
| [x claude skill ls](#x-claude-skill-ls) | Listar todas as skills disponíveis nos âmbitos de utilizador e de projeto |
| [x claude skill add](#x-claude-skill-add) | Adiciona uma skill ao utilizador ou ao projeto |
| [x claude skill rm](#x-claude-skill-rm) | Remover uma skill do utilizador ou do projeto |
| [x claude skill use](#x-claude-skill-use) | Ativa a skill especificada no ambiente global do utilizador, equivalente a add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | Desativar a Skill especificada no ambiente de utilizador global, equivalente a rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | Gerar uma lista de skills recomendadas com base nos ficheiros de contexto do projeto atual. |


### x claude skill info

Mostrar as informações de índice da Skill especificada


- **Utilização**:

```sh
x claude skill info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o ID da Skill |


### x claude skill ll

Listar os modelos de skill disponíveis


- **Utilização**:

```sh
x claude skill ll
```

### x claude skill ls

Listar todas as skills disponíveis nos âmbitos de utilizador e de projeto


- **Utilização**:

```sh
x claude skill ls
```

### x claude skill add

Adiciona uma skill ao utilizador ou ao projeto


- **Utilização**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da Skill a adicionar |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--global`, `-g` | Adicionar a Skill ao ambiente de utilizador global |


### x claude skill rm

Remover uma skill do utilizador ou do projeto


- **Utilização**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill a remover |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--global`, `-g` | Remover a skill do ambiente global do utilizador |


### x claude skill use

Ativa a skill especificada no ambiente global do utilizador, equivalente a add --global


- **Utilização**:

```sh
x claude skill use <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da Skill a adicionar |


### x claude skill unuse

Desativar a Skill especificada no ambiente de utilizador global, equivalente a rm --global


- **Utilização**:

```sh
x claude skill unuse <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill a remover |


### x claude skill suggest

Gerar uma lista de skills recomendadas com base nos ficheiros de contexto do projeto atual.


- **Utilização**:

```sh
x claude skill suggest
```
---
url: /pt-pt/mod/gemini/cli.md
---
# x gemini cli

Utilizar a CLI do Gemini lançada oficialmente pela Google


::: tip
CLI do Gemini: https://github.com/google-gemini/gemini-cli
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | Gerir o mecanismo de skills na CLI do Gemini ao nível do utilizador |


### x gemini cli skill

Gerir o mecanismo de skills na CLI do Gemini ao nível do utilizador


- **Exemplos**:

Ativar o skill docx da anthropics no ambiente de utilizador global

```sh
x gemini cli skill use anthropics/docx
```

Desativar o skill docx da anthropics no ambiente de utilizador global

```sh
x gemini cli skill unuse anthropics/docx
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | Mostrar as informações de índice da Skill especificada |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | Listar os modelos de skill disponíveis |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | Lista de skills ativadas |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | Adicionar um skill ao utilizador ou projeto |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | Remover um skill do utilizador ou projeto |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | Ativar o Skill especificado no ambiente de utilizador global |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | Desativar o Skill especificado no ambiente de utilizador global |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | Gerar uma lista de skills recomendados com base nos ficheiros de contexto do projeto atual |


### x gemini cli skill info

Mostrar as informações de índice da Skill especificada


- **Utilização**:

```sh
x gemini cli skill info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o ID da Skill |


### x gemini cli skill ll

Listar os modelos de skill disponíveis


- **Utilização**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

Lista de skills ativadas


- **Utilização**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

Adicionar um skill ao utilizador ou projeto


- **Utilização**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill a adicionar |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--global`, `-g` | Adicionar o skill ao ambiente de utilizador global |


### x gemini cli skill rm

Remover um skill do utilizador ou projeto


- **Utilização**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill a remover |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--global`, `-g` | Remover o skill do ambiente de utilizador global |


### x gemini cli skill use

Ativar o Skill especificado no ambiente de utilizador global


- **Utilização**:

```sh
x gemini cli skill use <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill |


### x gemini cli skill unuse

Desativar o Skill especificado no ambiente de utilizador global


- **Utilização**:

```sh
x gemini cli skill unuse <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill |


### x gemini cli skill suggest

Gerar uma lista de skills recomendados com base nos ficheiros de contexto do projeto atual


- **Utilização**:

```sh
x gemini cli skill suggest
```
---
url: /pt-br/mod/gemini/cli.md
---
# x gemini cli

Usando a CLI do Gemini oficialmente lançada pelo Google


::: tip
CLI do Gemini: https://github.com/google-gemini/gemini-cli
:::


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | Gerenciar o mecanismo de skills na CLI do Gemini no nível de usuário |


### x gemini cli skill

Gerenciar o mecanismo de skills na CLI do Gemini no nível de usuário


- **Exemplo**:

Habilitar o skill docx da anthropics no ambiente de usuário global

```sh
x gemini cli skill use anthropics/docx
```

Desabilitar o skill docx da anthropics no ambiente de usuário global

```sh
x gemini cli skill unuse anthropics/docx
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | Mostrar as informações de índice do Skill especificado |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | Listar os modelos de skill disponíveis |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | Lista de skills ativados |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | Adicionar um skill ao usuário ou projeto |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | Remover um skill do usuário ou projeto |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | Habilitar o Skill especificado no ambiente de usuário global |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | Desabilitar o Skill especificado no ambiente de usuário global |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | Gerar uma lista de skills recomendados com base nos arquivos de contexto do projeto atual |


### x gemini cli skill info

Mostrar as informações de índice do Skill especificado


- **Uso**:

```sh
x gemini cli skill info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o ID do Skill |


### x gemini cli skill ll

Listar os modelos de skill disponíveis


- **Uso**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

Lista de skills ativados


- **Uso**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

Adicionar um skill ao usuário ou projeto


- **Uso**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do skill a adicionar |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--global`, `-g` | Adicionar o skill ao ambiente de usuário global |


### x gemini cli skill rm

Remover um skill do usuário ou projeto


- **Uso**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do skill a remover |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--global`, `-g` | Remover o skill do ambiente de usuário global |


### x gemini cli skill use

Habilitar o Skill especificado no ambiente de usuário global


- **Uso**:

```sh
x gemini cli skill use <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill |


### x gemini cli skill unuse

Desabilitar o Skill especificado no ambiente de usuário global


- **Uso**:

```sh
x gemini cli skill unuse <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill |


### x gemini cli skill suggest

Gerar uma lista de skills recomendados com base nos arquivos de contexto do projeto atual


- **Uso**:

```sh
x gemini cli skill suggest
```
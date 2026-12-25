---
url: /pt-pt/mod/codex/skill.md
---
# x codex skill

Gerir o mecanismo de skills no Codex ao nível do utilizador

## Exemplos

Ativar a skill docx da anthropics no ambiente global do utilizador

```sh
x codex skill use anthropics/docx
```

Desativar a skill docx da anthropics no ambiente global do utilizador

```sh
x codex skill unuse anthropics/docx
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | Mostrar as informações de índice da Skill especificada |
| [x codex skill ll](#x-codex-skill-ll) | Listar os modelos de skill disponíveis |
| [x codex skill ls](#x-codex-skill-ls) | Lista de skills ativadas |
| [x codex skill add](#x-codex-skill-add) | Adicionar uma skill ao utilizador ou ao projeto |
| [x codex skill rm](#x-codex-skill-rm) | Remover uma skill do utilizador ou do projeto |
| [x codex skill use](#x-codex-skill-use) | Ativar a skill especificada no ambiente global do utilizador |
| [x codex skill unuse](#x-codex-skill-unuse) | Desativar a skill especificada no ambiente global do utilizador |
| [x codex skill suggest](#x-codex-skill-suggest) | Gerar uma lista de skills recomendadas com base nos ficheiros de contexto do projeto atual. |


### x codex skill info

Mostrar as informações de índice da Skill especificada


- **Utilização**:

```sh
x codex skill info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o ID da Skill |


### x codex skill ll

Listar os modelos de skill disponíveis


- **Utilização**:

```sh
x codex skill ll
```

### x codex skill ls

Lista de skills ativadas


- **Utilização**:

```sh
x codex skill ls
```

### x codex skill add

Adicionar uma skill ao utilizador ou ao projeto


- **Utilização**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill a adicionar |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--global`, `-g` | Adicionar a skill ao ambiente global do utilizador |


### x codex skill rm

Remover uma skill do utilizador ou do projeto


- **Utilização**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill a remover |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--global`, `-g` | Remover a skill do ambiente global do utilizador |


### x codex skill use

Ativar a skill especificada no ambiente global do utilizador


- **Utilização**:

```sh
x codex skill use <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill |


### x codex skill unuse

Desativar a skill especificada no ambiente global do utilizador


- **Utilização**:

```sh
x codex skill unuse <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da skill |


### x codex skill suggest

Gerar uma lista de skills recomendadas com base nos ficheiros de contexto do projeto atual.


- **Utilização**:

```sh
x codex skill suggest
```
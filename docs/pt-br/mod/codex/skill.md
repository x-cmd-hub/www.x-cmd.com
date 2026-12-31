---
url: /pt-br/mod/codex/skill.md
---
# x codex skill

Gerenciar o mecanismo de skills no Codex em nível de usuário

## Exemplo

Ativar o skill docx da anthropics no ambiente global do usuário

```sh
x codex skill use anthropics/docx
```

Desativar o skill docx da anthropics no ambiente global do usuário

```sh
x codex skill unuse anthropics/docx
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | Mostrar as informações de índice do Skill especificado |
| [x codex skill ll](#x-codex-skill-ll) | Listar os modelos de skill disponíveis |
| [x codex skill ls](#x-codex-skill-ls) | Lista de skills ativados |
| [x codex skill add](#x-codex-skill-add) | Adicionar um skill ao usuário ou ao projeto |
| [x codex skill rm](#x-codex-skill-rm) | Remover um skill do usuário ou do projeto |
| [x codex skill use](#x-codex-skill-use) | Ativar o Skill especificado no ambiente global do usuário |
| [x codex skill unuse](#x-codex-skill-unuse) | Desativar o Skill especificado no ambiente global do usuário |
| [x codex skill suggest](#x-codex-skill-suggest) | Gerar uma lista de skills recomendados com base nos arquivos de contexto do projeto atual. |


### x codex skill info

Mostrar as informações de índice do Skill especificado


- **Uso**:

```sh
x codex skill info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o ID do Skill |


### x codex skill ll

Listar os modelos de skill disponíveis


- **Uso**:

```sh
x codex skill ll
```

### x codex skill ls

Lista de skills ativados


- **Uso**:

```sh
x codex skill ls
```

### x codex skill add

Adicionar um skill ao usuário ou ao projeto


- **Uso**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do skill a adicionar |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--global`, `-g` | Adicionar o skill ao ambiente global do usuário |


### x codex skill rm

Remover um skill do usuário ou do projeto


- **Uso**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do skill a remover |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--global`, `-g` | Remover o skill do ambiente global do usuário |


### x codex skill use

Ativar o Skill especificado no ambiente global do usuário


- **Uso**:

```sh
x codex skill use <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do skill |


### x codex skill unuse

Desativar o Skill especificado no ambiente global do usuário


- **Uso**:

```sh
x codex skill unuse <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do skill |


### x codex skill suggest

Gerar uma lista de skills recomendados com base nos arquivos de contexto do projeto atual.


- **Uso**:

```sh
x codex skill suggest
```
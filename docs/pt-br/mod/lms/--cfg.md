---
url: /pt-br/mod/lms/--cfg.md
---
# x lms --cfg

Gerenciar a configuração

## Uso

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | Limpar todos os valores padrão da sessão atual e restaurar os valores padrão do registro de configuração |
| [x lms --cfg cat](#x-lms-cfg-cat) | Listar todos os valores atuais na sessão |


### x lms --cfg clear

Limpar todos os valores padrão da sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

Listar todos os valores atuais na sessão


- **Uso**:

```sh
x lms --cfg cat
```
---
url: /pt-pt/mod/doubao/--cfg.md
---
# x doubao --cfg

Gerir itens de configuração como apikey e model

## Exemplos

Definir o modelo predefinido como doubao-seed-evolving.

```sh
x doubao --cfg model="doubao-seed-evolving"
```

Apresentar a configuração atual do módulo doubao.

```sh
x doubao --cfg cat
```

## Utilização

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | Limpar todos os valores predefinidos definidos na sessão atual e restaurar os valores predefinidos dos registos de configuração |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | Listar todos os valores atuais da sessão |


### x doubao --cfg clear

Limpar todos os valores predefinidos definidos na sessão atual e restaurar os valores predefinidos dos registos de configuração


- **Utilização**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

Listar todos os valores atuais da sessão


- **Utilização**:

```sh
x doubao --cfg cat
```
---
url: /pt-pt/mod/deepseek/--cfg.md
---
# x deepseek --cfg

Gerir itens de configuração como apikey e model

## Exemplos

Definir deepseek-reasoner como modelo predefinido.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

Apresentar a configuração atual do módulo deepseek.

```sh
x deepseek --cfg cat
```

## Utilização

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | Listar todos os valores atuais na sessão |


### x deepseek --cfg clear

Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

Listar todos os valores atuais na sessão


- **Utilização**:

```sh
x deepseek --cfg cat
```
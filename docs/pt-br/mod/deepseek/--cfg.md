---
url: /pt-br/mod/deepseek/--cfg.md
---
# x deepseek --cfg

Gerenciar itens de configuração como apikey e model

## Exemplo

Definir deepseek-reasoner como modelo padrão.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

Exibir a configuração atual do módulo deepseek.

```sh
x deepseek --cfg cat
```

## Uso

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | Listar todos os valores atuais na sessão |


### x deepseek --cfg clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

Listar todos os valores atuais na sessão


- **Uso**:

```sh
x deepseek --cfg cat
```
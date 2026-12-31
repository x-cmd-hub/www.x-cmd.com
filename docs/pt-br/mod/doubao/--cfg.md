---
url: /pt-br/mod/doubao/--cfg.md
---
# x doubao --cfg

Gerenciar itens de configuração como apikey e model

## Exemplo

Definir o modelo padrão como doubao-seed-evolving.

```sh
x doubao --cfg model="doubao-seed-evolving"
```

Exibir a configuração atual do módulo doubao.

```sh
x doubao --cfg cat
```

## Uso

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão dos registros de configuração |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | Listar todos os valores atuais da sessão |


### x doubao --cfg clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão dos registros de configuração


- **Uso**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

Listar todos os valores atuais da sessão


- **Uso**:

```sh
x doubao --cfg cat
```
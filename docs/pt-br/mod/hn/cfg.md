---
url: /pt-br/mod/hn/cfg.md
---
# x hn cfg

Gerenciar itens de configuração como tempo de armazenamento de dados, localização dos dados e proxy, etc

## Uso

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x hn cfg cat](#x-hn-cfg-cat) | Listar todos os valores atuais na sessão |


### x hn cfg clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x hn cfg clear
```

### x hn cfg cat

Listar todos os valores atuais na sessão


- **Uso**:

```sh
x hn cfg cat
```
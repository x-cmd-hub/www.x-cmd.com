---
url: /pt-pt/mod/hn/cfg.md
---
# x hn cfg

Gerir itens de configuração como o tempo de armazenamento de dados, a localização dos dados e o proxy, etc.

## Utilização

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x hn cfg cat](#x-hn-cfg-cat) | Listar todos os valores atuais na sessão |


### x hn cfg clear

Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x hn cfg clear
```

### x hn cfg cat

Listar todos os valores atuais na sessão


- **Utilização**:

```sh
x hn cfg cat
```
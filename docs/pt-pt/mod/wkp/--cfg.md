---
url: /pt-pt/mod/wkp/--cfg.md
---
# x wkp --cfg

Gerir itens de configuração como proxy e endpoint da API


::: info
- proxy: Configurar o proxy de rede para os pedidos à API
- endpoint: Definir o endpoint da API para os pedidos, não é necessário
:::


## Utilização

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | Limpar todos os valores predefinidos da sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | Obter todos os valores atuais da sessão |


### x wkp --cfg clear

Limpar todos os valores predefinidos da sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

Obter todos os valores atuais da sessão


- **Utilização**:

```sh
x wkp --cfg cat
```
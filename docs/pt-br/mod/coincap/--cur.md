---
url: /pt-br/mod/coincap/--cur.md
---
# x coincap --cur

Gerenciamento de valores padrão da sessão atual


::: info
- apikey: Configurar a chave de API do CoinCap
- proxy: Configurar o proxy de rede para requisições à API
:::


## Uso

```sh
x coincap --cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x coincap --cur clear](#x-coincap-cur-clear) | Limpa todos os valores padrão definidos na sessão atual e restaura os valores padrão do registro de configuração |


### x coincap --cur clear

Limpa todos os valores padrão definidos na sessão atual e restaura os valores padrão do registro de configuração


- **Uso**:

```sh
x coincap --cur clear
```
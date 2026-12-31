---
url: /pt-br/mod/kimi/--cur.md
---
# x kimi --cur

Gerenciamento dos valores padrão da sessão atual


::: info
- apikey: Configurar a chave de API da chave kimi code
- model: Configurar o modelo da IA do kimi code
- endpoint: Configurar o endpoint, não necessário
- proxy: Configurar o proxy de rede para as requisições da API
:::


## Uso

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x kimi --cur ls](#x-kimi-cur-ls) | Listar todos os valores atuais na sessão |


### x kimi --cur clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

Listar todos os valores atuais na sessão


- **Uso**:

```sh
x kimi --cur ls
```
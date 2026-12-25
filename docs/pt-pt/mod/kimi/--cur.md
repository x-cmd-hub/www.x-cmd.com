---
url: /pt-pt/mod/kimi/--cur.md
---
# x kimi --cur

Gestão dos valores predefinidos da sessão atual


::: info
- apikey: Configurar a chave de API da chave kimi code
- model: Configurar o modelo da IA do kimi code
- endpoint: Configurar o endpoint, não necessário
- proxy: Configurar o proxy de rede para os pedidos à API
:::


## Utilização

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x kimi --cur ls](#x-kimi-cur-ls) | Listar todos os valores atuais na sessão |


### x kimi --cur clear

Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

Listar todos os valores atuais na sessão


- **Utilização**:

```sh
x kimi --cur ls
```
---
url: /pt-pt/mod/gemini/--cur.md
---
# x gemini --cur

Gestão dos valores predefinidos da sessão atual


::: info
- apikey: definir a chave de API da chave gemini
- model: definir o modelo do Gemini AI
- endpoint: definir o endpoint, não necessário
- proxy: definir o proxy de rede para pedidos de API
:::


## Utilização

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração |


### x gemini --cur clear

Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x gemini --cur clear
```
---
url: /pt-br/mod/gemini/--cur.md
---
# x gemini --cur

Gerenciamento de valores padrão da sessão atual


::: info
- apikey: definir a chave de API da chave gemini
- model: definir o modelo do Gemini AI
- endpoint: definir o endpoint, não necessário
- proxy: definir o proxy de rede para requisições de API
:::


## Uso

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |


### x gemini --cur clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x gemini --cur clear
```
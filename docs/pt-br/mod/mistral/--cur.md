---
url: /pt-br/mod/mistral/--cur.md
---
# x mistral --cur

Gerenciamento dos valores padrão da sessão atual


::: info
- apikey: Definir a chave de API do mistral
- model: Definir o modelo do mistral ai
- endpoint: Definir o endpoint, não é necessário
- proxy: Definir o proxy de rede para as requisições de API
:::


## Uso

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x mistral --cur ls](#x-mistral-cur-ls) | Listar todos os valores atuais na sessão |


### x mistral --cur clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

Listar todos os valores atuais na sessão


- **Uso**:

```sh
x mistral --cur ls
```
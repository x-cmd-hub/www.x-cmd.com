---
url: /pt-pt/mod/mistral/--cur.md
---
# x mistral --cur

Gestão dos valores predefinidos da sessão atual


::: info
- apikey: Definir a chave de API do mistral
- model: Definir o modelo do mistral ai
- endpoint: Definir o endpoint, não é necessário
- proxy: Definir o proxy de rede para os pedidos à API
:::


## Utilização

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x mistral --cur ls](#x-mistral-cur-ls) | Listar todos os valores atuais na sessão |


### x mistral --cur clear

Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

Listar todos os valores atuais na sessão


- **Utilização**:

```sh
x mistral --cur ls
```
---
url: /pt-br/mod/moonshot/--cur.md
---
# x moonshot --cur

Gerenciamento dos valores padrão da sessão atual


::: info
- apikey: definir a chave de API da moonshot
- model: definir o modelo de IA da moonshot
- endpoint: definir o endpoint, não é necessário
- proxy: configurar o proxy de rede para requisições à API
:::


## Uso

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | Listar todos os valores atuais na sessão |


### x moonshot --cur clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

Listar todos os valores atuais na sessão


- **Uso**:

```sh
x moonshot --cur ls
```
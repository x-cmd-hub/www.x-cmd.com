---
url: /pt-pt/mod/moonshot/--cur.md
---
# x moonshot --cur

Gestão dos valores predefinidos da sessão atual


::: info
- apikey: definir a chave de API da moonshot
- model: definir o modelo de IA da moonshot
- endpoint: definir o endpoint, não é necessário
- proxy: configurar o proxy de rede para pedidos à API
:::


## Utilização

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | Listar todos os valores atuais na sessão |


### x moonshot --cur clear

Limpar todos os valores predefinidos na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Utilização**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

Listar todos os valores atuais na sessão


- **Utilização**:

```sh
x moonshot --cur ls
```
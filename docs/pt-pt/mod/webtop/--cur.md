---
url: /pt-pt/mod/webtop/--cur.md
---
# x webtop --cur

A configuração do webtop que gere a sessão atual

## Exemplos

Ao configurar a sessão atual para ativar o contentor webtop, é usado por predefinição o ambiente de sistema Ubuntu

```sh
x webtop --cur os=ubuntu
```

Listar todos os valores atuais da sessão

```sh
x webtop --cur ls
```

## Utilização

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | Limpar todas as configurações predefinidas da sessão atual e restaurar os valores predefinidos dos registos de configuração |
| [x webtop --cur ls](#x-webtop-cur-ls) | Listar todos os valores atuais da sessão |


### x webtop --cur clear

Limpar todas as configurações predefinidas da sessão atual e restaurar os valores predefinidos dos registos de configuração


- **Utilização**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

Listar todos os valores atuais da sessão


- **Utilização**:

```sh
x webtop --cur|cur ls
```
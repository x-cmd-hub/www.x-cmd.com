---
url: /pt-br/mod/webtop/--cur.md
---
# x webtop --cur

A configuração do webtop que gerencia a sessão atual

## Exemplo

Ao configurar a sessão atual para habilitar o contêiner webtop, o ambiente de sistema Ubuntu é usado por padrão

```sh
x webtop --cur os=ubuntu
```

Listar todos os valores atuais da sessão

```sh
x webtop --cur ls
```

## Uso

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | Limpar todas as configurações padrão da sessão atual e restaurar os valores padrão dos registros de configuração |
| [x webtop --cur ls](#x-webtop-cur-ls) | Listar todos os valores atuais da sessão |


### x webtop --cur clear

Limpar todas as configurações padrão da sessão atual e restaurar os valores padrão dos registros de configuração


- **Uso**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

Listar todos os valores atuais da sessão


- **Uso**:

```sh
x webtop --cur|cur ls
```
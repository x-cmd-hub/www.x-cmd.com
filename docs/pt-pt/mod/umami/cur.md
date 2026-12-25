---
url: /pt-pt/mod/umami/cur.md
---
# x umami cur

Configuração do módulo Umami para gerir a sessão atual

## Utilização

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | Limpar todas as predefinições definidas na sessão atual e restaurar os valores predefinidos do registo de configuração |
| [x umami cur ls](#x-umami-cur-ls) | Listar todos os valores atuais na sessão |


### x umami cur clear

Limpar todas as predefinições definidas na sessão atual e restaurar os valores predefinidos do registo de configuração


- **Exemplos**:

Limpar todas as configurações da sessão atual

```sh
x umami cur clear
```

- **Utilização**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

Listar todos os valores atuais na sessão


- **Exemplos**:

Apresentar a configuração da sessão atual

```sh
x umami cur ls
```

- **Utilização**:

```sh
x umami cur|--cur ls
```
---
url: /pt-br/mod/umami/cur.md
---
# x umami cur

Configuração do módulo Umami para gerenciar a sessão atual

## Uso

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | Limpar todos os padrões definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x umami cur ls](#x-umami-cur-ls) | Listar todos os valores atuais na sessão |


### x umami cur clear

Limpar todos os padrões definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Exemplo**:

Limpar todas as configurações da sessão atual

```sh
x umami cur clear
```

- **Uso**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

Listar todos os valores atuais na sessão


- **Exemplo**:

Exibir a configuração da sessão atual

```sh
x umami cur ls
```

- **Uso**:

```sh
x umami cur|--cur ls
```
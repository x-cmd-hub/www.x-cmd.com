---
url: /pt-br/mod/abox/login.md
---
# x abox login

Entrar no contêiner (iniciar o bash)


::: tip Inicia um shell bash no contêiner para operá-lo diretamente.
Se nenhum nome de contêiner for especificado, o login ocorre por padrão no contêiner chamado "abox-0".
:::


## Exemplo

Entrar no contêiner padrão

```sh
x abox login
```

Entrar no contêiner chamado mybox

```sh
x abox login mybox
```

## Uso

```sh
x abox login <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner (opcional, padrão abox-0) |

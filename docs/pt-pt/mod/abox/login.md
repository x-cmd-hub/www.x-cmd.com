---
url: /pt-pt/mod/abox/login.md
---
# x abox login

Entrar no contentor (iniciar o bash)


::: tip Inicia uma shell bash no contentor para o operar diretamente.
Se não for especificado nenhum nome de contentor, o login é feito por defeito no contentor chamado "abox-0".
:::


## Exemplos

Entrar no contentor predefinido

```sh
x abox login
```

Entrar no contentor chamado mybox

```sh
x abox login mybox
```

## Utilização

```sh
x abox login <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor (opcional, predefinição abox-0) |

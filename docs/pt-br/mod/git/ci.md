---
url: /pt-br/mod/git/ci.md
---
# x git ci

registrar as alterações no repositório com mensagem de commit gerada por IA opcional


::: tip Sem `-m`, a IA é chamada automaticamente para gerar uma mensagem conforme
o Conventional Commits com base em `git diff`.

Com `-m`, usa a mensagem especificada. Os demais argumentos são repassados ao `git commit` nativo.
:::


## Exemplo

Exemplo: gerar a mensagem de commit com IA (com base no git diff)

```sh
x git ci
```

Exemplo: commitar com a mensagem especificada

```sh
x git ci -m 'feat: add user login'
```

Exemplo: combinar -m com --author

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Uso

```sh
x git ci|commit <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende as opções de `git commit` (--amend, --author, -S, etc.) |

---
url: /pt-pt/mod/git/ci.md
---
# x git ci

registar as alterações no repositório com mensagem de commit gerada por IA opcional


::: tip Sem `-m`, a IA é chamada automaticamente para gerar uma mensagem segundo
o Conventional Commits com base em `git diff`.

Com `-m`, usa a mensagem especificada. Os restantes argumentos são passados ao `git commit` nativo.
:::


## Exemplos

Exemplo: gerar a mensagem de commit com IA (com base no git diff)

```sh
x git ci
```

Exemplo: fazer commit com a mensagem especificada

```sh
x git ci -m 'feat: add user login'
```

Exemplo: combinar -m com --author

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Utilização

```sh
x git ci|commit <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende as opções de `git commit` (--amend, --author, -S, etc.) |

---
url: /pt-br/mod/man.md
---
# x man

Um comando man aprimorado para navegar e pesquisar páginas de man de forma interativa, com referência rápida tldr e explicação de linha de comando

## Exemplo

Exemplo: navegar interativamente por todas as páginas do man com fzf

```sh
x man
```

Exemplo: Ver a página do man do comando ssh

```sh
x man ssh
```

Exemplo: Ver a referência rápida do tldr para ssh

```sh
x man :ssh
```

Exemplo: pesquisar páginas do man que contenham 'disk'

```sh
x man -k disk
```

Exemplo: Listar e selecionar páginas do man usando fzf

```sh
x man --fzf
```

Exemplo: Explicar as opções do comando tar usando mankier

```sh
x man --explain "tar -czvf"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x man -k](/pt-br/mod/man/-k.md) | Encontrar palavra-chave nas páginas do man |
| [x man --explain](/pt-br/mod/man/--explain.md) | Explicar comandos usando mankier |
| [x man --fzf](/pt-br/mod/man/--fzf.md) | Listar todas as páginas do man no sistema atual usando fzf |

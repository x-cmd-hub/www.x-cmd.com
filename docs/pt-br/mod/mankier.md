---
url: /pt-br/mod/mankier.md
---
# x mankier

Um cliente de linha de comando para pesquisar e navegar nas páginas de manual do ManKier pela API do ManKier. Para saber mais sobre o ManKier, acesse https://www.mankier.com/about

## Exemplo

"Exemplo: explicar o comando tar e suas opções"

```sh
x mankier explain "tar -czvf"
```

"Exemplo: explicar as opções do comando 'jq -cr'"

```sh
x mankier explain jq -cr
```

"Exemplo: pesquisar páginas de manual que começam com 'ls'"

```sh
x mankier query ls
```

"Exemplo: pesquisar páginas de manual sobre regex com a interface interativa"

```sh
x mankier query --app regex
```

"Exemplo: obter a página de manual detalhada de jq.1"

```sh
x mankier page jq.1
```

"Exemplo: pesquisar nvme no site do ManKier via DDGo"

```sh
x mankier : nvme
```

"Exemplo: obter o conteúdo da seção NAME da página de manual do tar"

```sh
x mankier section NAME tar
```

"Exemplo: obter todos os links de referência da página de manual do tar"

```sh
x mankier ref tar
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mankier explain](/pt-br/mod/mankier/explain.md) | Explicar um comando de shell |
| [x mankier query](/pt-br/mod/mankier/query.md) | Pesquisar páginas de manual |
| [x mankier page](/pt-br/mod/mankier/page.md) | Obter detalhes de uma página de manual |
| [x mankier section](/pt-br/mod/mankier/section.md) | Obter o conteúdo de uma seção de uma página de manual |
| [x mankier ref](/pt-br/mod/mankier/ref.md) | Obter todas as conexões de e para uma página de manual |
| [x mankier ddgo](/pt-br/mod/mankier/ddgo.md) | Pesquisar informações relevantes no site do ManKier usando o DuckDuckGo |

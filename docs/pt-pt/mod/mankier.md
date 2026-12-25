---
url: /pt-pt/mod/mankier.md
---
# x mankier

Um cliente de linha de comandos para pesquisar e navegar nas páginas de manual do ManKier através da API do ManKier. Para saber mais sobre o ManKier, acede a https://www.mankier.com/about

## Exemplos

"Exemplo: explicar o comando tar e as suas opções"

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

"Exemplo: pesquisar nvme no site do ManKier através do DDGo"

```sh
x mankier : nvme
```

"Exemplo: obter o conteúdo da secção NAME da página de manual do tar"

```sh
x mankier section NAME tar
```

"Exemplo: obter todas as ligações de referência da página de manual do tar"

```sh
x mankier ref tar
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mankier explain](/pt-pt/mod/mankier/explain.md) | Explicar um comando de shell |
| [x mankier query](/pt-pt/mod/mankier/query.md) | Pesquisar páginas de manual |
| [x mankier page](/pt-pt/mod/mankier/page.md) | Obter detalhes de uma página de manual |
| [x mankier section](/pt-pt/mod/mankier/section.md) | Obter o conteúdo de uma secção de uma página de manual |
| [x mankier ref](/pt-pt/mod/mankier/ref.md) | Obter todas as ligações de e para uma página de manual |
| [x mankier ddgo](/pt-pt/mod/mankier/ddgo.md) | Pesquisar informações relevantes no site do ManKier com o DuckDuckGo |

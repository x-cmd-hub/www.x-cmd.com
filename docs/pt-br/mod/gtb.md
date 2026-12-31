---
url: /pt-br/mod/gtb.md
---
# x gtb

Pesquisar e navegar livros no Projeto Gutenberg. Para obter informações sobre o Projeto Gutenberg, acesse https://www.gutenberg.org/

## Exemplo

Exemplo: Listar todos os livros disponíveis

```sh
x gtb
```

Exemplo: Pesquisar livros de Dumas

```sh
x gtb search Dumas
```

Exemplo: Pesquisar Shakespeare com UI interativa

```sh
x gtb search Shakespeare --app
```

Exemplo: Explorar interativamente o livro com ID 100

```sh
x gtb show 100
```

Exemplo: Obter o texto original do livro com ID 100

```sh
x gtb txt 100
```

Exemplo: Abrir o livro com ID 100 no navegador

```sh
x gtb open 100
```

Exemplo: Pesquisar dumas via DDGo

```sh
x gtb : dumas
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gtb search](/pt-br/mod/gtb/search.md) | Pesquisar livros que atendem a certos critérios |
| [x gtb meta](/pt-br/mod/gtb/meta.md) | Obter os locais de dados dos livros e listar todos os livros |
| [x gtb ddgo](/pt-br/mod/gtb/ddgo.md) | Pesquisar informações com o DuckDuckGo |
| [x gtb txt](/pt-br/mod/gtb/txt.md) | Obter o texto original do livro |
| [x gtb show](/pt-br/mod/gtb/show.md) | Explorar interativamente o conteúdo do livro |
| [x gtb open](/pt-br/mod/gtb/open.md) | Abrir o resultado da pesquisa no navegador padrão |

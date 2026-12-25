---
url: /pt-pt/mod/gtb.md
---
# x gtb

Pesquisar e explorar livros no Projeto Gutenberg. Para obter informações sobre o Projeto Gutenberg, acede a https://www.gutenberg.org/

## Exemplos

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

Exemplo: Pesquisar dumas através do DDGo

```sh
x gtb : dumas
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gtb search](/pt-pt/mod/gtb/search.md) | Pesquisar livros que cumpram certos critérios |
| [x gtb meta](/pt-pt/mod/gtb/meta.md) | Obter os locais de dados dos livros e listar todos os livros |
| [x gtb ddgo](/pt-pt/mod/gtb/ddgo.md) | Pesquisar informações com o DuckDuckGo |
| [x gtb txt](/pt-pt/mod/gtb/txt.md) | Obter o texto original do livro |
| [x gtb show](/pt-pt/mod/gtb/show.md) | Explorar interativamente o conteúdo do livro |
| [x gtb open](/pt-pt/mod/gtb/open.md) | Abrir o resultado da pesquisa no navegador predefinido |

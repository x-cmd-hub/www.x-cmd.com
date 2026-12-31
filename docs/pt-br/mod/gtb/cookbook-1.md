---
url: /pt-br/mod/gtb/cookbook-1.md
---

# x gtb - busca e navegação de ebooks do Project Gutenberg

O módulo `x gtb` oferece uma interface de linha de comando prática para buscar e navegar por ebooks no Project Gutenberg. O Project Gutenberg é uma grande biblioteca digital com uma vasta coleção de livros de domínio público.

## Buscar livros

Você pode usar o comando `search` ou `s` para buscar livros que atendam a critérios específicos.

```bash
x gtb search [keyword]
```

Por exemplo, para buscar livros que contenham "Dumas":

```bash
x gtb search Dumas
```

Você pode usar o parâmetro `--csv` para imprimir os resultados em formato CSV, ou o parâmetro `--app` para ver os resultados em uma UI interativa:

```bash
x gtb search --csv Dumas  # Saída no formato CSV
x gtb search --app Dumas  # Visualização em UI interativa
```

## Ver os metadados do livro

O comando `meta` permite ver o local de armazenamento dos dados dos livros e listar todos eles:

```bash
x gtb meta
```

Você pode usar o subcomando `which` para ver o local de armazenamento dos dados dos livros:

```bash
x gtb meta which
```

Da mesma forma, o subcomando `ls` lista todos os livros e aceita os parâmetros `--csv` e `--app`:

```bash
x gtb meta ls  # Listar todos os livros
x gtb meta ls --csv # Saída no formato CSV
x gtb meta ls --app # Visualização em UI interativa
```

## Buscar usando o DuckDuckGo

O comando `x gtb : [keyword]` usa o DuckDuckGo para buscar informações relacionadas no site do Project Gutenberg:

```bash
x gtb : dumas  # Buscar "dumas" no DuckDuckGo
```

## Obter o conteúdo de texto do livro

O comando `txt` obtém o conteúdo de texto original de um livro indicado:

```bash
x gtb txt [book_id]
```

Por exemplo, para obter o conteúdo de texto do livro com ID 100:

```bash
x gtb txt 100
```

## Navegar pelos livros interativamente

O comando `show` permite navegar pelo conteúdo do livro interativamente:

```bash
x gtb show [book_id]
```

Por exemplo, para navegar interativamente pelo livro com ID 100:

```bash
x gtb show 100
```

## Abrir o livro no navegador

O comando `open` abre o livro no navegador padrão, com suporte a três formatos: EPUB, texto e metadados:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

Por exemplo, para abrir a versão EPUB do livro com ID 100 no navegador padrão:

```bash
x gtb open 100 --pub
```

## Início rápido

Estes são alguns exemplos de comandos `x gtb` mais usados:

::::ul
:::li `x gtb`
Lista todos os livros
:::

:::li `x gtb search Dumas`
Busca livros que contenham "Dumas"
:::

:::li `x gtb : dumas`
Busca "dumas" usando o DuckDuckGo
:::

:::li `x gtb show 100`
Obtém as informações detalhadas do livro com ID 100
:::
::::

::: tip
Para mais usos dos comandos, veja a documentação oficial.
:::

Para mais informações, visite [https://x-cmd.com](https://x-cmd.com)

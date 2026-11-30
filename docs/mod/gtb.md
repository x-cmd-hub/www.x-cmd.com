---
url: /mod/gtb.md
---
# x gtb

Search and browse books on Project Gutenberg. For information about Project Gutenberg, please visit https://www.gutenberg.org/

## Examples

Example: List all available books

```sh
x gtb
```

Example: Search for books by Dumas

```sh
x gtb search Dumas
```

Example: Search Shakespeare with interactive UI

```sh
x gtb search Shakespeare --app
```

Example: Interactively browse book ID 100

```sh
x gtb show 100
```

Example: Get original text of book ID 100

```sh
x gtb txt 100
```

Example: Open book ID 100 in browser

```sh
x gtb open 100
```

Example: Search dumas via DDGo

```sh
x gtb : dumas
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gtb search](/mod/gtb/search.md) | Search the book meeting certain criteria |
| [x gtb meta](/mod/gtb/meta.md) | Get the book data locations and list all books |
| [x gtb ddgo](/mod/gtb/ddgo.md) | Search for information using DuckDuckGo |
| [x gtb txt](/mod/gtb/txt.md) | Get the original text of the book |
| [x gtb show](/mod/gtb/show.md) | Browsing book content interactively |
| [x gtb open](/mod/gtb/open.md) | Open the search content with the default browser |

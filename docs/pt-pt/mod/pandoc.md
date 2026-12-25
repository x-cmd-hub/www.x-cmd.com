---
url: /pt-pt/mod/pandoc.md
---
# x pandoc

O pandoc é uma ferramenta de código aberto para conversão de documentos que permite transformar ficheiros entre vários formatos, incluindo Markdown, HTML e PDF.

Este módulo dá prioridade ao comando pandoc disponível no ambiente atual. Se não for encontrado, ajuda o utilizador a descarregá-lo e a usá-lo automaticamente.

## Exemplos

Converter um ficheiro Markdown num ficheiro HTML

```sh
x pandoc -s input.md -o output.html
```

Converter uma página web para markdown

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

Listar todos os formatos de entrada suportados

```sh
x pandoc --list-input-formats
```

Equivalente ao comando `pandoc --help`

```sh
x pandoc -- -help
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pandoc --](/pt-pt/mod/pandoc/--.md) | Executar diretamente o comando 'pandoc' |

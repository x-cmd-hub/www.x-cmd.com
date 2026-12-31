---
url: /pt-br/mod/pandoc.md
---
# x pandoc

O pandoc é uma ferramenta de código aberto para conversão de documentos que permite transformar arquivos entre vários formatos, incluindo Markdown, HTML e PDF.

Este módulo prioriza o uso do comando pandoc disponível no ambiente atual. Se não for encontrado, ajudará o usuário a baixá-lo e usá-lo automaticamente.

## Exemplo

Converter um arquivo Markdown em um arquivo HTML

```sh
x pandoc -s input.md -o output.html
```

Converter uma página da web para markdown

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pandoc --](/pt-br/mod/pandoc/--.md) | Executar diretamente o comando 'pandoc' |

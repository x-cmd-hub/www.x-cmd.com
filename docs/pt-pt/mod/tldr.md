---
url: /pt-pt/mod/tldr.md
---
# x tldr

O conteúdo vem do projeto [tldr-pages](https://github.com/tldr-pages/tldr). Isto é diferente do documento de ajuda. O conteúdo fornecido por este módulo são os exemplos de utilização mais comuns e as instruções dos comandos.


::: tip
As variáveis NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND e ___X_CMD_TLDR_ENABLE_COLOR afetam a apresentação dos documentos tldr
:::

::: tip A aplicação fzf oferece os seguintes atalhos de função:
`ctrl-w`: Alternar a quebra de linha na janela de pré-visualização

`ctrl-R`: Alterar o layout da janela de pré-visualização
:::


## Exemplos

Exemplo: ver a utilização comum do comando git

```sh
x tldr git
```

Exemplo: ver a utilização do subcomando git checkout

```sh
x tldr git checkout
```

Exemplo: navegar interativamente por todos os documentos TLDR com fzf

```sh
x tldr --fz
```

Exemplo: usar o atalho tlfz para iniciar o navegador fzf

```sh
x tlfz
```

Exemplo: definir o idioma preferido como chinês simplificado; depois, 'x tldr git' é apresentado em chinês

```sh
x tldr --lang zh
```

Exemplo: apresentar diretamente o conteúdo TLDR do python

```sh
x tldr --cat python
```

Exemplo: ver o caminho dos ficheiros de documentação do comando tar

```sh
x tldr --which tar
```

Exemplo: atualizar os recursos de documentação do TLDR

```sh
x tldr --update
```

## Utilização

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do comando |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--help`, `-h` | Mostrar a ajuda |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tldr --version](/pt-pt/mod/tldr/--version.md) | Mostrar a versão atual do tldr |
| [x tldr --update](/pt-pt/mod/tldr/--update.md) | Atualizar o ficheiro de recursos do tldr |
| [x tldr --ls](/pt-pt/mod/tldr/--ls.md) | Listar todos os comandos e exemplos de código possíveis |
| [x tldr --lang](/pt-pt/mod/tldr/--lang.md) | Definir o idioma preferido ou mostrar os idiomas candidatos (predefinição: inglês) |
| [x tldr --which](/pt-pt/mod/tldr/--which.md) | Ver o caminho do documento tldr correspondente ao comando |
| [x tldr --cat](/pt-pt/mod/tldr/--cat.md) | Apresentar os documentos tldr de comandos ou de exemplos de código em linguagens de programação |
| [x tldr --app](/pt-pt/mod/tldr/--app.md) | Apresentar o documento tldr do comando com a aplicação |
| [x tldr --fz](/pt-pt/mod/tldr/--fz.md) | Pesquisar e visualizar páginas TLDR com fzf |

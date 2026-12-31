---
url: /pt-br/mod/tldr.md
---
# x tldr

O conteúdo vem do projeto [tldr-pages](https://github.com/tldr-pages/tldr). Isso é diferente do documento de ajuda. O conteúdo fornecido por este módulo são os exemplos de uso mais comuns e as instruções dos comandos.


::: tip
As variáveis NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND e ___X_CMD_TLDR_ENABLE_COLOR afetam a exibição dos documentos tldr
:::

::: tip O aplicativo fzf oferece os seguintes atalhos de função:
`ctrl-w`: Alternar quebra de linha na janela de pré-visualização

`ctrl-R`: Alterar o layout da janela de pré-visualização
:::


## Exemplo

Exemplo: ver o uso comum do comando git

```sh
x tldr git
```

Exemplo: ver o uso do subcomando git checkout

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

Exemplo: definir o idioma preferido como chinês simplificado; depois, 'x tldr git' é exibido em chinês

```sh
x tldr --lang zh
```

Exemplo: exibir diretamente o conteúdo TLDR do python

```sh
x tldr --cat python
```

Exemplo: ver o caminho dos arquivos de documentação do comando tar

```sh
x tldr --which tar
```

Exemplo: atualizar os recursos de documentação do TLDR

```sh
x tldr --update
```

## Uso

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do comando |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--help`, `-h` | Mostrar a ajuda |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tldr --version](/pt-br/mod/tldr/--version.md) | Mostrar a versão atual do tldr |
| [x tldr --update](/pt-br/mod/tldr/--update.md) | Atualizar o arquivo de recursos do tldr |
| [x tldr --ls](/pt-br/mod/tldr/--ls.md) | Listar todos os comandos e exemplos de código possíveis |
| [x tldr --lang](/pt-br/mod/tldr/--lang.md) | Definir o idioma preferido ou mostrar os candidatos de idioma (padrão: inglês) |
| [x tldr --which](/pt-br/mod/tldr/--which.md) | Ver o caminho do documento tldr correspondente ao comando |
| [x tldr --cat](/pt-br/mod/tldr/--cat.md) | Exibir os documentos tldr de comandos ou de exemplos de código em linguagens de programação |
| [x tldr --app](/pt-br/mod/tldr/--app.md) | Exibir o documento tldr do comando com o app |
| [x tldr --fz](/pt-br/mod/tldr/--fz.md) | Pesquisar e visualizar páginas TLDR com fzf |

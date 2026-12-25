---
url: /pt-pt/mod/sed.md
---
# x sed

O sed (Stream Editor) é uma ferramenta poderosa de processamento de texto que tem suporte ao processamento contínuo de grandes quantidades de texto. É adequado para operações como pesquisar, substituir, inserir e eliminar conteúdo de ficheiros.

Este módulo usa principalmente o fzf para pré-visualizar interativamente as alterações no conteúdo do texto, permitindo que os utilizadores vejam dinamicamente os efeitos das alterações de expressão e vejam diferenças contextuais no texto.

Na janela de pré-visualização do fzf, podes usar a tecla `ctrl-s` para usar o diff e ver diferenças contextuais no conteúdo do texto.

## Exemplos

Exemplo: Vê interativamente os efeitos de pesquisar e substituir texto por expressões

```sh
x sed <test.txt
```

Exemplo: Pré-visualizar alterações no ficheiro test.txt usando o fzf

```sh
x sed --fzfapp test.txt
```

Exemplo: Substituir 'world' por 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Exemplo: Substituir globalmente todos os 'foo' por 'bar' no ficheiro

```sh
x sed 's/foo/bar/g' file.txt
```

Exemplo: Imprimir as linhas 2 a 5 do ficheiro

```sh
x sed -n '2,5p' file.txt
```

Exemplo: Eliminar linhas que contêm pattern

```sh
x sed '/pattern/d' file.txt
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sed --fzfapp](/pt-pt/mod/sed/--fzfapp.md) | Usar o fzf para fornecer uma aplicação interativa para o sed |
| [x sed --cmd](/pt-pt/mod/sed/--cmd.md) | Executar diretamente o comando sed |

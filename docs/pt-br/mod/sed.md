---
url: /pt-br/mod/sed.md
---
# x sed

O sed (Stream Editor) é uma ferramenta poderosa de processamento de texto que suporta o processamento de grandes quantidades de texto de forma contínua. É adequado para operações como pesquisar, substituir, inserir e excluir conteúdo de arquivos.

Este módulo usa principalmente o fzf para pré-visualizar interativamente as alterações no conteúdo do texto, permitindo que os usuários vejam dinamicamente os efeitos das alterações de expressão e vejam diferenças contextuais no texto.

Na janela de pré-visualização do fzf, você pode usar a tecla `ctrl-s` para usar o diff e ver diferenças contextuais no conteúdo do texto.

## Exemplo

Exemplo: Veja interativamente os efeitos de pesquisar e substituir texto por expressões

```sh
x sed <test.txt
```

Exemplo: Pré-visualizar alterações no arquivo test.txt usando o fzf

```sh
x sed --fzfapp test.txt
```

Exemplo: Substituir 'world' por 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Exemplo: Substituir globalmente todos os 'foo' por 'bar' no arquivo

```sh
x sed 's/foo/bar/g' file.txt
```

Exemplo: Imprimir as linhas 2 a 5 do arquivo

```sh
x sed -n '2,5p' file.txt
```

Exemplo: Excluir linhas que contêm pattern

```sh
x sed '/pattern/d' file.txt
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x sed --fzfapp](/pt-br/mod/sed/--fzfapp.md) | Usar o fzf para fornecer um aplicativo interativo para o sed |
| [x sed --cmd](/pt-br/mod/sed/--cmd.md) | Executar diretamente o comando sed |

---
url: /pt-pt/mod/sd.md
---
# x sd

sd (search & displace) é uma ferramenta de pesquisa e substituição de texto que usa a sintaxe comum de expressões regulares, semelhante ao sed, mas com foco em operações de substituição, tornando-a mais intuitiva e legível.

Este módulo utiliza principalmente o fzf para pré-visualizar interativamente as alterações no conteúdo do texto, permitindo que os utilizadores vejam dinamicamente os efeitos das mudanças nas expressões. Também acrescenta a possibilidade de utilização direta sem instalação.

Na janela de pré-visualização do fzf, podes usar o atalho `ctrl-s` para tirar partido do diff e ver as diferenças contextuais no conteúdo do texto.

## Exemplos

Ver interativamente os efeitos da pesquisa e substituição de texto por expressão

```sh
x sd <test.txt
```

Pré-visualizar as alterações feitas no ficheiro test.txt usando fzf

```sh
x sd --fzfapp test.txt
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sd --fzfapp](/pt-pt/mod/sd/--fzfapp.md) | Usar fzf para fornecer uma aplicação interativa para o sd |
| [x sd --cmd](/pt-pt/mod/sd/--cmd.md) | Executar o comando sd diretamente |

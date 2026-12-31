---
url: /pt-br/mod/sd.md
---
# x sd

sd (search & displace) é uma ferramenta de busca e substituição de texto que usa a sintaxe comum de expressões regulares, semelhante ao sed, mas com foco em operações de substituição, tornando-a mais intuitiva e legível.

Este módulo utiliza principalmente o fzf para pré-visualizar interativamente as alterações no conteúdo do texto, permitindo que os usuários vejam dinamicamente os efeitos das mudanças nas expressões. Ele também adiciona a possibilidade de uso direto sem instalação.

Na janela de pré-visualização do fzf, você pode usar o atalho `ctrl-s` para aproveitar o diff e ver as diferenças contextuais no conteúdo do texto.

## Exemplo

Ver interativamente os efeitos da busca e substituição de texto por expressão

```sh
x sd <test.txt
```

Pré-visualizar as alterações feitas no arquivo test.txt usando fzf

```sh
x sd --fzfapp test.txt
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x sd --fzfapp](/pt-br/mod/sd/--fzfapp.md) | Usar fzf para fornecer um aplicativo interativo para o sd |
| [x sd --cmd](/pt-br/mod/sd/--cmd.md) | Executar o comando sd diretamente |

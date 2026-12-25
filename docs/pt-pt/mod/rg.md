---
url: /pt-pt/mod/rg.md
---
# x rg

rg (ripgrep) é uma ferramenta de pesquisa moderna semelhante ao grep que permite procurar recursivamente linhas que correspondam a um padrão regex dentro do diretório atual.

`x rg` é um módulo melhorado baseado no comando rg, concebido para melhorar a experiência do utilizador com o rg. As melhorias específicas são as seguintes:
1. Instalação simplificada do rg: se o rg não for encontrado no ambiente atual, `x rg` descarrega e instala o rg através do sistema x-cmd pkg de uma forma que não afeta o ambiente do utilizador.
2. Fornece o comando `--fzfapp`: oferece uma forma interativa de usar o comando rg com fzf.


::: tip Atalhos de teclado no modo interativo:
`alt-a`: Selecionar todos os itens correspondentes

`alt-d`: Desmarcar todos os itens selecionados

`ctrl-/`: Ocultar ou mostrar a janela de pré-visualização

`ctrl-o`: Editar os itens selecionados com um editor

`ctrl-t`: Alternar entre os modos de pesquisa Ripgrep e Fzf
:::


## Exemplos

Uso do fzf para fornecer pesquisa em aplicação interativa para o rg no diretório atual

```sh
x rg
```

Uso do fzf para fornecer uma aplicação interativa para que o rg processe os resultados do comando `x ascii`.

```sh
x ascii | x rg
```

Usa o fzf para fornecer pesquisa em aplicação interativa com rg para um diretório ou ficheiro especificado

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x rg --fzfapp](/pt-pt/mod/rg/--fzfapp.md) | Uso do fzf para fornecer uma aplicação interativa para o rg |
| [x rg --cmd](/pt-pt/mod/rg/--cmd.md) | Executar o comando rg diretamente |

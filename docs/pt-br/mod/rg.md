---
url: /pt-br/mod/rg.md
---
# x rg

rg (ripgrep) é uma ferramenta de busca moderna semelhante ao grep que suporta buscar recursivamente por linhas que correspondem a um padrão regex dentro do diretório atual.

`x rg` é um módulo aprimorado baseado no comando rg, projetado para melhorar a experiência do usuário com rg. As melhorias específicas são as seguintes:
1. Instalação simplificada do rg: se o rg não for encontrado no ambiente atual, `x rg` baixará e instalará o rg por meio do sistema x-cmd pkg de uma forma que não afeta o ambiente do usuário.
2. Fornece o comando `--fzfapp`: oferece uma forma interativa de usar o comando rg com fzf.


::: tip Atalhos de teclado no modo interativo:
`alt-a`: Selecionar todos os itens correspondentes

`alt-d`: Desmarcar todos os itens selecionados

`ctrl-/`: Ocultar ou mostrar a janela de pré-visualização

`ctrl-o`: Editar os itens selecionados com um editor

`ctrl-t`: Alternar entre os modos de busca Ripgrep e Fzf
:::


## Exemplo

Uso do fzf para fornecer busca em aplicativo interativo para rg no diretório atual

```sh
x rg
```

Uso do fzf para fornecer um aplicativo interativo para que o rg processe os resultados do comando `x ascii`.

```sh
x ascii | x rg
```

Use o fzf para fornecer busca em aplicativo interativo com rg para um diretório ou arquivo especificado

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x rg --fzfapp](/pt-br/mod/rg/--fzfapp.md) | Uso do fzf para fornecer um aplicativo interativo para rg |
| [x rg --cmd](/pt-br/mod/rg/--cmd.md) | Executar o comando rg diretamente |

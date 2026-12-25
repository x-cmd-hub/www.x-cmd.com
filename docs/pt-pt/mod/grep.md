---
url: /pt-pt/mod/grep.md
---
# x grep

O grep é uma poderosa ferramenta de pesquisa de texto utilizada para procurar

linhas que correspondam a padrões específicos em ficheiros ou na entrada padrão.

Este módulo recorre ao fzf para fornecer uma aplicação interativa para o grep,

permitindo ver os resultados dos comandos em tempo real.

## Exemplos

Exemplo: Lançar a aplicação interativa para pesquisar no diretório atual

```sh
x grep
```

Exemplo: Usar a pesquisa interativa do fzf

```sh
x grep --fz
```

Exemplo: Receber dados de um pipe e pesquisar interativamente

```sh
x ascii | x grep
```

Exemplo: Pesquisar no diretório especificado

```sh
x grep --fzfapp ~/.x-cmd.root
```

Exemplo: Executar diretamente o comando grep

```sh
x grep --cmd "pattern" file.txt
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x grep --fz](/pt-pt/mod/grep/--fz.md) | Usar o fzf para fornecer uma aplicação interativa para o grep |
| [x grep --cmd](/pt-pt/mod/grep/--cmd.md) | Executar diretamente o comando grep |

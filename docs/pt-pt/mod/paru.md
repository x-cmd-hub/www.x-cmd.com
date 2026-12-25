---
url: /pt-pt/mod/paru.md
---
# x paru

`x paru` é uma ferramenta que melhora o auxiliar AUR `paru`, concebida para utilizadores do Arch Linux.

Simplifica muito o processo de encontrar, selecionar e instalar pacotes ao integrar o `fzf`, uma poderosa ferramenta interativa de pesquisa difusa.

Encapsula as funcionalidades comuns do `paru` em subcomandos mais intuitivos, como `ls` (para listar os pacotes instalados) e `info` (para ver informações detalhadas do pacote), oferecendo assim aos utilizadores uma experiência de gestão de pacotes mais eficiente e agradável.

## Exemplos

Usar o fzf como interface interativa para selecionar as aplicações que pretendes instalar

```sh
x paru fz
```

Ver os detalhes do pacote 'x-cmd'

```sh
x paru info x-cmd
```

Ver a lista de pacotes

```sh
x paru ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x paru fz](/pt-pt/mod/paru/fz.md) | Usa o fzf como interface interativa para selecionar as aplicações que queres instalar |
| [x paru ls](/pt-pt/mod/paru/ls.md) | Ver a lista de pacotes |
| [x paru info](/pt-pt/mod/paru/info.md) | Ver informações detalhadas sobre um pacote |

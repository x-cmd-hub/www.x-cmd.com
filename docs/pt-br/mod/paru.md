---
url: /pt-br/mod/paru.md
---
# x paru

`x paru` é uma ferramenta de aprimoramento para o auxiliar AUR `paru`, projetada para usuários do Arch Linux.

Ela simplifica muito o processo de encontrar, selecionar e instalar pacotes integrando o `fzf`, uma poderosa ferramenta de busca difusa interativa.

Ela encapsula as funcionalidades comuns do `paru` em subcomandos mais intuitivos, como `ls` (para listar os pacotes instalados) e `info` (para ver informações detalhadas do pacote), oferecendo assim aos usuários uma experiência de gerenciamento de pacotes mais eficiente e amigável.

## Exemplo

Usar o fzf como interface interativa para selecionar os aplicativos que deseja instalar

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x paru fz](/pt-br/mod/paru/fz.md) | Usa o fzf como interface interativa para selecionar os aplicativos que deseja instalar |
| [x paru ls](/pt-br/mod/paru/ls.md) | Ver a lista de pacotes |
| [x paru info](/pt-br/mod/paru/info.md) | Ver informações detalhadas sobre um pacote |

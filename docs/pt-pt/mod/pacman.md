---
url: /pt-pt/mod/pacman.md
---
# x pacman

Melhora a experiência da linha de comando do pacman com interface interativa, gerenciamento de espelhos e configuração de proxy

## Exemplos

Pesquisar e instalar programas usando um aplicativo interativo.

```sh
x pacman
```

Instalar o fzf.

```sh
x pacman install fzf
```

Atualizar os dados locais e atualizar o sistema.

```sh
x pacman -Syu
```

Consultar a documentação de ajuda do comando pacman nativo.

```sh
x pacman -- -h
```

## Utilização

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `pacman` |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--runmain`, `--` | Executar o comando pacman diretamente. |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pacman install](/pt-pt/mod/pacman/install.md) | Instalar programas (em um ambiente interativo, o APP interativo é usado por padrão). |
| [x pacman browse](/pt-pt/mod/pacman/browse.md) | Abrir o Wiki do pacman no navegador |
| [x pacman ls](/pt-pt/mod/pacman/ls.md) | Listar os programas instalados |
| [x pacman la](/pt-pt/mod/pacman/la.md) | Listar os programas instaláveis |
| [x pacman proxy](/pt-pt/mod/pacman/proxy.md) | Exibir ou alterar o proxy atual usado pelo pacman |
| [x pacman mirror](/pt-pt/mod/pacman/mirror.md) | Exibir ou alterar o espelho atual usado pelo pacman |

---
url: /pt-pt/mod/pacman.md
---
# x pacman

Melhora a experiência da linha de comandos do pacman com interface interativa, gestão de espelhos e configuração de proxy

## Exemplos

Pesquisar e instalar programas através de uma aplicação interativa.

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
| [x pacman install](/pt-pt/mod/pacman/install.md) | Instalar programas (num ambiente interativo, é usada por defeito a APP interativa). |
| [x pacman browse](/pt-pt/mod/pacman/browse.md) | Abrir o Wiki do pacman no navegador |
| [x pacman ls](/pt-pt/mod/pacman/ls.md) | Listar os programas instalados |
| [x pacman la](/pt-pt/mod/pacman/la.md) | Listar os programas instaláveis |
| [x pacman proxy](/pt-pt/mod/pacman/proxy.md) | Mostrar ou alterar o proxy atual usado pelo pacman |
| [x pacman mirror](/pt-pt/mod/pacman/mirror.md) | Mostrar ou alterar o espelho atual usado pelo pacman |

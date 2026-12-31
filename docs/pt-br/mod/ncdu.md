---
url: /pt-br/mod/ncdu.md
---
# x ncdu

ncdu (NCurses Disk Usage) é um analisador de uso de disco com uma interface de usuário em modo de texto.

Este módulo prioriza o uso do comando local 'ncdu'. Se ele não estiver presente, o módulo baixa o 'ncdu' via 'pkg', executa-o diretamente sem instalação e não modifica seu ambiente nem as dependências do sistema.

## Exemplo

Use 'ncdu' para ver o uso de disco do diretório atual.

```sh
x ncdu
```

Equivalente ao comando 'ncdu -h'

```sh
x ncdu -- -h
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ncdu --](/pt-br/mod/ncdu/--.md) | Executar diretamente o comando 'ncdu' |

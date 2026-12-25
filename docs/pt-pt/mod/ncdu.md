---
url: /pt-pt/mod/ncdu.md
---
# x ncdu

ncdu (NCurses Disk Usage) é um analisador de utilização do disco com uma interface de utilizador em modo de texto.

Este módulo dá prioridade ao uso do comando local 'ncdu'. Se não estiver presente, o módulo descarrega o 'ncdu' através do 'pkg', executa-o diretamente sem instalação e não modifica o teu ambiente nem as dependências do sistema.

## Exemplos

Usa o 'ncdu' para ver a utilização do disco no diretório atual.

```sh
x ncdu
```

Equivalente ao comando 'ncdu -h'

```sh
x ncdu -- -h
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ncdu --](/pt-pt/mod/ncdu/--.md) | Executar diretamente o comando 'ncdu' |

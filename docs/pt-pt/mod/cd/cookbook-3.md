---
url: /pt-pt/mod/cd/cookbook-3.md
---

# x cd (3) - Exploração por abreviação e exploração para frente

## Explorar diretórios com caminhos abreviados

O comando `c` permite procurar diretórios usando caminhos abreviados e saltar para eles.

Por exemplo, com o comando `c /u/b`. Primeiro, ele verifica se o diretório `/u/b` existe. Se existir, muda de diretório imediatamente; caso contrário, tu podes escolher criar o diretório `/u/b` ou procurar diretórios semelhantes (por exemplo, `/usr/bin`, `/Users/bun`).

```sh
c /u/b
```

Se existirem vários diretórios semelhantes, o **x-cmd** oferece um app interativo para refinares a pesquisa e saltar para o diretório desejado.

## Exploração para frente de subdiretórios

Depois de executar o comando `c -f`, o **x-cmd** oferece um app interativo que permite procurar e saltar para todos os subdiretórios.

```sh
c -f
```

Executar o comando `c -f [keyword]` garante que o app interativo aberto mostra apenas os subdiretórios relacionados à palavra-chave.

Por exemplo, para garantir que o app interativo aberto mostra apenas os subdiretórios cujo caminho contenha a string "theme":

```sh
c -f theme
```

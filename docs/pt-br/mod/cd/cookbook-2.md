---
url: /pt-br/mod/cd/cookbook-2.md
---

# x cd (2) - Retrocesso entre diretórios

## Busca interativa de diretórios pai

O comando `c ...` é um alias do comando `c -b`. Depois de executar o comando `c ...`, o **x-cmd** oferece um app interativo que permite buscar e saltar para todos os diretórios pai.

```sh
c ...
```

![c ...](/pt-br/image/mod/cd.2_1.webp)

Ao usar o comando `cd`, o `..` normalmente representa o diretório pai. Por isso, o **x-cmd** usa `...` para representar todos os diretórios pai.


## Retrocesso para diretórios pai que combinam com uma palavra-chave

Executar o comando `c .../[keyword]` garante que o app interativo aberto mostre apenas os diretórios pai relacionados à palavra-chave.

Por exemplo, para garantir que o app interativo aberto mostre apenas os diretórios pai que contenham a string "src" em seu caminho:

```sh
c .../src        # Equivalente ao comando `c -b src`
```

![c .../src](/pt-br/image/mod/cd.2_2.webp)

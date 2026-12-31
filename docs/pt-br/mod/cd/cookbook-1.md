---
url: /pt-br/mod/cd/cookbook-1.md
---

# x cd (1) - Diretório de histórico

## Busca interativa de diretórios do histórico

Ao rodar o comando `x cd`, o **x-cmd** oferece um APP interativo onde você pode buscar diretórios do histórico e navegar até eles.

```sh
x cd
```

Além disso, o `x cd` oferece o comando `c` como nome abreviado. Por exemplo, `c <dir>` equivale a `x cd <dir>`.

## Filtrar diretórios do histórico por palavra-chave

Rodar o comando `c ,[keyword]` garante que o APP interativo mostre apenas os diretórios do histórico relacionados à palavra-chave.

Por exemplo, para garantir que o APP interativo mostre apenas os diretórios do histórico cujo caminho contenha a string "src":

```sh
c ,src           # Equivalente ao comando `x cd ,src`
```

::: tip Salto rápido
Se apenas um diretório corresponder ao filtro de palavra-chave, ele vai direto para esse diretório em vez de abrir um APP interativo.
:::

## Preserve os hábitos de uso do comando `cd` original

O comando `c` preserva os hábitos de uso do comando `cd`. Migrar do `cd` para o `c` não traz nenhuma sobrecarga extra para o usuário.

::::ul
:::li `c ..` - Saltar para o diretório pai
:::
:::li `c -` - Ir para o diretório anterior
:::
::::

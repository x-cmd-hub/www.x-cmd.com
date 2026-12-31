---
url: /pt-br/mod/pb/cookbook-1.md
---

# x pb - Ferramenta de copiar e colar na linha de comando

O `x pb` é uma ferramenta de linha de comando poderosa para realizar operações de copiar e colar de forma conveniente em ambientes de linha de comando. Ele pode copiar a saída da linha de comando ou um conteúdo de texto para a área de transferência, e colar o conteúdo da área de transferência na linha de comando.

## Início rápido

O `x pb` oferece comandos simples e fáceis de usar:

::::ul
:::li Copiar
`x pb c <content>` copia `<content>` para a área de transferência. `<content>` pode ser uma string de texto ou dados lidos de um pipe
:::

:::li Colar
`x pb p` cola o conteúdo da área de transferência na linha de comando
:::
::::

## Exemplos de uso

### Copiar texto

Copie o texto "Hello, world!" para a área de transferência:

```bash
x pb c "Hello, world!"
```

### Copiar dados de um pipe

Copie a saída do comando `ls -l` para a área de transferência:

```bash
ls -l | x pb c
```

Isso equivale a:

```bash
x pb c < <(ls -l)
```

### Copiar o conteúdo de um arquivo

Copie o conteúdo do arquivo `data.csv` para a área de transferência:

```bash
x pb c < data.csv
```

Ou de forma mais concisa:

```bash
x pb < data.csv
```

### Colar o conteúdo da área de transferência

Cole o conteúdo da área de transferência na linha de comando:

```bash
x pb p
```

## Uso mais avançado

O `x pb` suporta comandos abreviados:

::::ul
:::li `x pb c`
Equivale a `x pb --copy` ou `x pb -c`
:::

:::li `x pb p`
Equivale a `x pb --paste` ou `x pb -p`
:::

:::li `x pb cp`
Equivale a `x pb --copy` ou `x pb -c`
:::
::::

## Resumo

O `x pb` oferece uma forma eficiente e conveniente de lidar com operações de copiar e colar na linha de comando, especialmente útil ao lidar com saídas de linha de comando ou passar dados para outros programas. Seus comandos concisos e uso flexível fazem dele uma ferramenta indispensável para lidar com dados de texto na linha de comando.

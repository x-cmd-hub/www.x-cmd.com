---
url: /es/mod/pb/cookbook-1.md
---

# x pb - Copiar y pegar en la línea de comandos

`x pb` es una potente herramienta de línea de comandos para realizar cómodamente operaciones de copiar y pegar en entornos de terminal. Puede copiar la salida de un comando o un contenido de texto al portapapeles, y pegar en la línea de comandos el contenido que hay en el portapapeles.

## Inicio rápido

`x pb` ofrece comandos sencillos y fáciles de usar:

::::ul
:::li Copiar
`x pb c <content>` copia `<content>` al portapapeles. `<content>` puede ser una cadena de texto o datos leídos desde una tubería
:::

:::li Pegar
`x pb p` pega en la línea de comandos el contenido del portapapeles
:::
::::

## Ejemplos de uso

### Copiar texto

Copia el texto "Hello, world!" al portapapeles:

```bash
x pb c "Hello, world!"
```

### Copiar datos de una tubería

Copia la salida del comando `ls -l` al portapapeles:

```bash
ls -l | x pb c
```

Esto es equivalente a:

```bash
x pb c < <(ls -l)
```

### Copiar el contenido de un archivo

Copia el contenido del archivo `data.csv` al portapapeles:

```bash
x pb c < data.csv
```

O de forma más concisa:

```bash
x pb < data.csv
```

### Pegar el contenido del portapapeles

Pega en la línea de comandos el contenido del portapapeles:

```bash
x pb p
```

## Uso más avanzado

`x pb` admite comandos abreviados:

::::ul
:::li `x pb c`
Equivale a `x pb --copy` o `x pb -c`
:::

:::li `x pb p`
Equivale a `x pb --paste` o `x pb -p`
:::

:::li `x pb cp`
Equivale a `x pb --copy` o `x pb -c`
:::
::::

## Resumen

`x pb` ofrece una forma eficiente y cómoda de gestionar las operaciones de copiar y pegar en la línea de comandos, sobre todo cuando se trata de salidas de comandos o de pasar datos a otros programas. Sus comandos concisos y su uso flexible lo convierten en una herramienta imprescindible para manejar datos de texto en la terminal.

---
url: /es/mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - Embellece tu terminal

## Previsualización interactiva de temas del terminal

El módulo `x theme` sirve para cambiar los estilos de visualización del prompt de la línea de comandos y las combinaciones de colores de los componentes interactivos de `x-cmd`, dejando el terminal más agradable a la vista y más personal.

Solo ejecuta el siguiente comando para abrir la app interactiva y recorrer de forma intuitiva los distintos temas del terminal:

```sh
x theme
```

![x theme](/es/image/mod/theme.1_1.webp)

- En la app interactiva puedes elegir y ajustar temas de forma cómoda:
    - La **parte superior** muestra la lista de temas:
        - **Más a la izquierda** están las categorías de temas, como `cvus`, `scv` y demás;
        - **En el centro** están las distintas combinaciones de componentes, como `el` para el estilo sobrio o `dracula` para el estilo oscuro;
        - **Más a la derecha** están los esquemas de color, como `blue-1`, `orange-2` y demás.
    - La **parte inferior** muestra la previsualización en tiempo real del tema seleccionado, para que puedas probarlo antes de aplicarlo.

## Ver el tema que estás usando

Los nombres de los temas siguen el formato `<combinación_de_componentes/esquema_de_color>`, como `el/1` o `el/blue-2`.

`el` representa la combinación de componentes, `blue` indica que el tono principal es el azul, `1` representa colores más claros y `2` colores más oscuros.

```sh
x theme current
```

![x theme current](/es/image/mod/theme.1_2.webp)

## Aplicar un tema

El módulo `x theme` trae `120+` temas integrados. Con el comando `x theme ls -a` puedes ver rápidamente todos los temas disponibles.

Si quieres cambiar el tema del terminal, puedes usar el comando `x theme use` para aplicar un tema nuevo en el entorno global:

::::ul
::: li Aplicar el tema `el`

```sh
x theme use el
```

:::
::: li Aplicar el tema `dracula/orange-1`

```sh
x theme use dracula/orange-1
```

:::
::: li Modo de tema aleatorio

```sh
x theme use random
```

:::
::::

![x theme use random](/es/image/mod/theme.1_3.webp)

::: tip
El `random` mencionado arriba es un modo de tema aleatorio que escoge un tema distinto cada vez que abres una sesión de shell nueva, así la interfaz del terminal se mantiene fresca. (Bástate con verlo como un tema de Easter egg~)
:::

---
[Más] Para saber más sobre el módulo de temas, visita el sitio oficial de x-cmd - x-cmd.com/mod/theme

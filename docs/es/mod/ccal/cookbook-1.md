---
url: /es/mod/ccal/cookbook-1.md
---

# x ccal - Tu asistente de calendario lunar en la terminal

Para los usuarios chinos, el calendario lunar, los términos solares, las festividades tradicionales y los indicadores favorables y desfavorables del almanaque son referencias importantes para la vida diaria y la planificación de las festividades. Sin embargo, el comando estándar `cal` de Unix/Linux solo ofrece una vista concisa del calendario gregoriano y no cubre la información de la cultura tradicional.
`x ccal` se creó exactamente para eso: una herramienta de calendario para la terminal pensada para los usuarios chinos, que ofrece en la línea de comandos información completa sobre el calendario lunar y el almanaque.

Con `x ccal` puedes consultar rápidamente en la terminal las fechas lunares, los términos solares, las festividades tradicionales, el calendario de festivos e incluso los indicadores favorables y desfavorables del almanaque, sin páginas web ni apps móviles. Integra interfaces interactivas potentes, búsqueda difusa y cambio entre varias vistas, y ofrece a los aficionados a la terminal un soporte del calendario lunar elegante y práctico.

## Inicio rápido: vista general del calendario interactivo

El uso más habitual e intuitivo de `x ccal` es ejecutar el comando directamente. Muestra el calendario gregoriano y el lunar del mes actual en modo interactivo.

```sh
# Equivale a x ccal fz
x ccal
```

![ccal_fz](/es/image/mod/ccal.1_1.webp)

Al ejecutar `x ccal` entras por defecto en la vista de calendario interactivo basada en `fzf` (equivale a ejecutar `x ccal fz`).
Esta vista muestra claramente las fechas gregorianas del mes actual y, junto a ellas, las fechas lunares, los días de la semana, las festividades y los puntos "favorables" y "a evitar" del almanaque, de modo que la información lunar se lee de un vistazo.

::: tip Resumen de las funciones interactivas
`x ccal` trae varias funciones interactivas prácticas:
:::

::::ul
:::li **Navegación por páginas**: usa `Ctrl-p` para saltar al mes anterior y `Ctrl-n` para saltar al mes siguiente.
:::li **Búsqueda difusa**: escribe fechas gregorianas (por ejemplo, `2023-10-01`), nombres de festividades (como `Mid-Autumn Festival`, `Qingming`) o incluso palabras clave difusas; `fzf` las localiza enseguida y la búsqueda gana mucha eficiencia.
:::li **Cambio de vista**: además de la vista diaria por defecto, x-cmd ofrece una **vista mensual** y una **vista anual**. Cambia entre vistas con TAB y ENTER.
:::

:::
:::
::::

### Vista mensual: términos solares y festivos de un vistazo

En la vista mensual puedes ver de un vistazo los 24 términos solares, las fechas de fiesta y los días de trabajo desplazados de cada mes.
Además de cambiar con `TAB` en la vista diaria, puedes lanzar la vista mensual directamente con el subcomando `fzm`.

```sh
x ccal fzm
```

![ccal_fzm](/es/image/mod/ccal.1_2.webp)

### Vista anual: festividades y signo del zodiaco

Si quieres consultar las fechas de las festividades tradicionales de un año concreto, el signo del zodiaco de ese año y si hay mes intercalario, la vista anual es la mejor opción.
Igual que en las demás vistas, puedes cambiar con `TAB` o lanzar la vista anual directamente con el subcomando `fzy`.

```sh
x ccal fzy
```

![ccal_fzy](/es/image/mod/ccal.1_3.webp)

## Consultar información detallada de una fecha

La vista interactiva sirve para ojear y buscar, pero si solo necesitas obtener rápido la información detallada del almanaque de un día concreto (fecha lunar, troncos celestiales y ramas terrestres, estrella de turno, indicadores favorables y desfavorables, etc.), el subcomando `info` es una opción más directa.

### Ver los detalles de hoy

Si quieres conocer la información detallada de hoy, ejecuta el subcomando `info` sin ningún parámetro:

```sh
x ccal info
```

![ccal_i](/es/image/mod/ccal.1_4.webp)

Este comando muestra la información detallada del almanaque para la fecha actual. Verás la fecha gregoriana, la fecha lunar, los troncos celestiales y las ramas terrestres del año, del mes y del día, la estrella de turno del día y, sobre todo, los puntos "favorables" y "a evitar" del almanaque. Esta información es valiosa para quienes siguen las costumbres tradicionales.

### Ver una fecha concreta

El subcomando `info` también permite consultar fechas concretas futuras o pasadas.

```sh
x ccal info 2025-6-20
```

![ccal_info](/es/image/mod/ccal.1_5.webp)

Solo tienes que añadir la fecha que quieres consultar detrás de `info` (formato: `YYYY`,`YYYY-MM`,`YYYY-MM-DD`), y `x ccal` te mostrará la información detallada del calendario para ese día.

## Personalización: ajusta `x ccal` a tu gusto

`x ccal` ofrece algunas opciones de configuración que permiten ajustar la presentación según tus preferencias. Usa la opción `--cfg` para ver o modificar estos ajustes.

### Cambiar los nombres de los días de la semana (`--cfg wdtitle`)

Algunas personas llaman a los días "lunes" (en chino, zhōuyī) y "martes" (en chino, zhōuèr), mientras que otras prefieren "lǐbàiyī" y "lǐbàièr", los nombres que en China provienen del calendario de los templos. Con la opción `--cfg` puedes pasar de una convención a otra sin esfuerzo.

```sh
x ccal --cfg wdtitle=libai
```

![ccal_cfg](/es/image/mod/ccal.1_6.webp)

Este comando cambia la forma en que se muestran los días de la semana en el calendario, del estilo por defecto "zhōu" (semana más número) al estilo "lǐbài" (el de los templos). Con `x ccal --cfg` puedes ver todas las opciones configurables y sus valores actuales.

## Más información

Visita nuestra página principal para más información: https://x-cmd.com/mod/ccal

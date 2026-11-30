---
url: /es/mod/ps/cookbook-1.md
---

# x ps - Tu visor de procesos de nueva generación

En Linux o macOS, el comando `ps` es un viejo amigo para ver los procesos en marcha. Pero a veces la salida en crudo de `ps` viene cargada de información y no resulta muy intuitiva para filtrar y trabajar. Ahora, con `x ps`, puedes gestionar y entender los procesos de tu sistema de una forma más moderna y amigable. `x ps` no solo ofrece información clara de los procesos, sino que además permite operaciones interactivas y cambiar el formato de salida sin complicaciones.

## Navegador interactivo de procesos: `x ps`

¿Cansado de desplazarte por listas largas de procesos en la terminal? Solo ejecuta el comando `x ps` y lanza un navegador de procesos interactivo:

```sh
x ps
```

![ps.1_1](/es/image/mod/ps.1_1.webp)
<!-- *(Diagrama: la interfaz real muestra la lista de procesos y las opciones de operación)* -->

Esta interfaz interactiva (normalmente basada en `x csv app`) muestra la información de los procesos en un formato de tabla claro, con el PID, el uso de CPU, el uso de memoria, la hora de inicio, los detalles del comando y más. Y además puedes:

:::: ul
::: li **Navegar**
Muévete por la lista de procesos con las flechas del teclado.
:::
::: li **Actuar sobre un proceso**
Cuando eliges una fila, suele aparecer un menú que te permite:

- Consultar los detalles de ese PID
- Enviar señales (TERM, INT, KILL, …)
- Ejecutar otras acciones rápidas

:::
::::

::: tip
Es como poner un frontend gráfico delante de tu comando `ps`, pero sigue corriendo en tu terminal: ligero y eficiente.
:::

## Salida en formato CSV: `x ps --csv`

Cuando necesitas la información de los procesos para procesarla en scripts, analizarla o importarla en una hoja de cálculo, el formato CSV (valores separados por comas) es sin duda la mejor opción. `x ps` ofrece la comodidad del parámetro `--csv` para convertir la información de los procesos en un CSV estructurado con una sola orden.

```sh
x ps --csv
```

![ps.1_2](/es/image/mod/ps.1_2.webp)
<!-- *(Diagrama: muestra el resultado de ps aux convertido al formato CSV)* -->

::: tip
Esta salida formateada es muy cómoda para el procesamiento automatizado posterior.
:::

## Pipes y salida JSON: `ps -ef | x ps --tojson`

La potencia de `x ps` también está en su capacidad de combinarse a la perfección con los comandos `ps` clásicos y otras herramientas a través de pipes. Si estás acostumbrado a la salida de `ps -ef`, o necesitas convertir la información de los procesos a JSON para llamadas a APIs o aplicaciones web, `x ps` lo resuelve sin esfuerzo.

```sh
ps -ef | x ps --tojson
```

![ps.1_3](/es/image/mod/ps.1_3.webp)
<!-- *(Diagrama: muestra la salida de ps -ef convertida al formato JSON)* -->

Este comando hace varias cosas:

1.  `ps -ef`: Primero ejecuta el comando estándar `ps -ef`, que devuelve la información en crudo de los procesos.
2.  `|`: Pasa la salida de `ps -ef` al siguiente comando a través de un pipe.
3.  `x ps --tojson`: `x ps` recibe la entrada del pipe y la convierte de forma inteligente al formato JSON. Por dentro intenta interpretar la entrada con un formato similar al de `ps`, luego la convierte a CSV y finalmente genera JSON.

---

`x ps` mejora mucho la usabilidad y la funcionalidad del comando `ps` clásico, con una interfaz interactiva y una conversión de formatos flexible. Ya sea para ver y gestionar procesos a diario o para necesidades más complejas de automatización con scripts, `x ps` puede hacer que tu experiencia en la línea de comandos sea más eficiente y agradable. ¡Pruébalo ahora!

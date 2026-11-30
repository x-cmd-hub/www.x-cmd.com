---
url: /es/mod/df/cookbook-1.md
---

# x df - Tu maestro en la gestión del espacio en disco

En el mantenimiento diario de sistemas Linux o macOS, el comando `df` (disk free) es nuestro asistente de referencia para consultar el uso de espacio del sistema de archivos. Pero a veces no solo quieres saber cuánto espacio está ocupado, sino también entender los atributos de montaje de esas particiones. Aquí entra en juego `x df`: combina con ingenio la salida del comando clásico `df` con la del comando `mount` para darte una vista de la información de disco más completa y legible.

`x df` no solo mejora la presentación de la información, sino que además admite varios formatos de salida: aplicaciones TUI interactivas, formatos CSV y TSV, y la salida en bruto de `df`. ¡Veamos juntos sus funcionalidades más potentes!

## Experiencia inteligente por defecto: `x df`

Cuando ejecutas `x df` directamente, muestra su lado "inteligente":

:::: ul
::: li **stdout es una TUI**
Arranca una TUI interactiva para explorar las particiones: sistema de archivos, tipo, tamaños, uso, **Mounted_path**, **Mounted_attr** y más.
:::
::: li **stdout se redirige o se encamina**
Usa TSV por defecto para el scripting y el procesamiento de texto posterior.
:::
::::

```sh
x df
```

La ventaja principal de este comando es que no es solo un envoltorio sencillo de `df`. Además ejecuta el comando `mount`, analiza su salida y añade con claridad las opciones de montaje (como `rw`, `noatime`, `nodiratime`, etc.) de cada partición a los resultados, de modo que entiendes bien las características de cada partición.

![df.1_1](/es/image/mod/df.1_1.webp)

::: tip
**Descripción de la cabecera:**
En distintos sistemas operativos, las cabeceras que muestra `x df` varían ligeramente para adaptarse a las características de sus respectivos comandos `df`:

- **Linux / Windows:** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS:** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## Salida en formato CSV: `x df --csv`

Para quienes necesitan importar la información de disco en hojas de cálculo (como Excel, Google Sheets, LibreOffice Calc) o usarla como entrada de otros programas de procesamiento de datos, el formato CSV (Comma-Separated Values) es sin duda la mejor opción.

Con el comando `x df --csv` obtienes fácilmente la información de las particiones de disco separada por comas. Cada fila representa una partición, los campos van separados por comas e incluyen además los atributos de montaje que aporta el comando `mount`.

```sh
x df --csv
```

![df.1_2](/es/image/mod/df.1_2.webp)

Esto hace que el análisis de datos y la generación de informes sean muy sencillos.

## Salida en formato TSV: `x df --tsv`

El formato TSV (Tab-Separated Values) es otro formato de intercambio de datos en texto plano muy popular, especialmente en herramientas de línea de comandos y scripts, porque suele manejar mejor los valores de campo que contienen comas.

El comando `x df --tsv` muestra la información de disco separada por tabuladores. Como se mencionó antes, este es también el formato predeterminado cuando `x df` escribe en un entorno que no es un terminal.

```sh
x df --tsv
```

![df.1_3](/es/image/mod/df.1_3.webp)

Este formato resulta muy adecuado para el procesamiento posterior con herramientas Unix estándar como `awk`, `cut`, `sort` y compañía.

## Salida de datos en bruto: `x df --raw`

A veces necesitas la salida más en bruto posible del comando `df` del sistema, pero quieres que tenga algo de organización básica, como ordenarla por nombre de sistema de archivos. La opción `x df --raw` está pensada justo para eso.

Ejecuta el comando `df` integrado en el sistema (en Linux suele ser `df -aTh`, en macOS es `df -aYkh`, salvo que uses la opción `--numeric`) y luego ordena su salida (excepto la fila de cabecera).

```sh
x df --raw
```

![df.1_4](/es/image/mod/df.1_4.webp)

Esta opción te da una salida de `df` limpia y ordenada, cómoda para análisis propios o para simplemente mirar los datos en bruto.

---

`x df` mejora muchísimo nuestra capacidad de ver y gestionar el espacio en disco al integrar la información de `df` y `mount` y ofrecer opciones de salida flexibles. Ya sea para exploración interactiva, automatización con scripts o importación y análisis de datos, `x df` ofrece soluciones cómodas y eficientes. Pruébalo ya y disfruta de la comodidad que trae!

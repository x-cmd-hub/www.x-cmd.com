---
url: /es/mod/xq/cookbook-1.md
---

# xq - Tu cuchillo faveurero para XML y HTML

Cuando trabajas con datos XML y HTML, es habitual encontrarse con un formato desordenado y con dificultades para extraer información concreta. xq, esta potente herramienta de línea de comandos, es como un cuchillo faveurero que te ayuda a solventar sin esfuerzo los distintos problemas que van apareciendo. Puede formatear código desordenado, extraer con precisión los datos que necesitas e incluso convertir los datos a un formato JSON muy cómodo de usar.

El módulo `x xq` prepara la herramienta xq por ti automáticamente y ofrece comodidades como un repl interactivo.

## Formatear XML y HTML: dejar el código legible

Uno de los detalles que más se alaban de xq es su potente capacidad de formateo. Es capaz de convertir código XML y HTML desordenado en estructuras bien organizadas, lo que mejora la legibilidad y la mantenibilidad.

**Formatear archivos XML:**

Con un único comando sencillo:

```bash
x xq <your-xml-file-path>
```

Sustituye `<your-xml-file-path>` por la ruta real de tu archivo XML. xq se encarga de formatear tu código XML y de mostrártelo con un formato claro.

**Formatear archivos HTML:**

En el caso de los archivos HTML, solo tienes que añadir el parámetro `-m`:

```bash
x xq -m <your-html-file-path>
```

De igual modo, sustituye `<your-html-file-path>` por la ruta real de tu archivo HTML.

**Procesar datos XML que llegan por una tubería:**

Si tus datos XML vienen de una tubería, por ejemplo:

```bash
x html testdata 301 | x xq
```

xq los maneja sin problema y formatea directamente los datos XML que salen de la tubería.

## XPath y selectores CSS: extracción precisa de datos

El verdadero potencial de xq está en sus potentes capacidades de extracción de datos. Puedes usar XPath y selectores CSS para extraer los datos objetivo con precisión quirúrgica.

**Selectores XPath:**

- Extraer el contenido de texto de todos los nodos llamados "body":

```bash
x html testdata 301 | x xq -x "//body"
```

- Extraer el valor del atributo "code" de todos los nodos "h1":

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**Selectores CSS:**

- Extraer contenido con el selector CSS "body > center":

```bash
x html testdata 301 | x xq -q "body > center"
```

- Extraer el valor del atributo "attr" de los nodos que coinciden con el selector CSS "head > center":

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- Extraer el contenido del nodo "head" con las etiquetas incluidas:

```bash
x html testdata 301 | x xq -n -q "head"
```

## Salida JSON: integración fluida con otras herramientas

xq no solo extrae datos, sino que además convierte los datos extraídos a formato JSON, lo que permite una integración fluida con otras herramientas y flujos de trabajo.

```bash
x html testdata 301 | x xq -j
```

Este comando convierte los datos XML/HTML ya procesados en una estructura JSON. Puedes ajustar el formato de la salida JSON con opciones como `--compact` y `-d` (definir la profundidad máxima).

## Opciones avanzadas: control fino

xq también ofrece algunas opciones avanzadas para controlar su comportamiento con mayor precisión:

- `-c|--color`: Activa la salida en color para que los resultados destaquen más.
- `--no-color`: Desactiva la salida en color.
- `--indent <number>`: Define el número de espacios de sangría para controlar la maquetación del código.
- `--tab`: Usa tabulaciones para la sangría.
- `-e|--extract <selector>`: Extrae un único nodo para afinar todavía más qué datos obtienes.

::: tip
xq admite selectores XPath y CSS para extraer datos con precisión desde XML/HTML
:::

## Resumen: despídete de los problemas con XML/HTML

xq es una herramienta de procesamiento de XML y HTML potente, flexible y fácil de usar. Reúne el formateo, la extracción de datos y la conversión a JSON en una sola, lo que la convierte en un asistente imprescindible para cualquier desarrollador o científico de datos. Prueba ahora estos ejemplos, explora más funciones de xq y despídete de los quebraderos de cabeza del procesamiento de XML/HTML.

---
url: /es/mod/hua/cookbook-1.md
---

# x hua - Tu biblioteca de bolsillo de clásicos chinos

En la era digital, ¿cómo puedes disfrutar cómodamente de las obras maestras de la literatura clásica china? El comando `x hua` te abre una puerta al mundo de la antigua sabiduría y la belleza poética. Es más que un comando: es como una biblioteca portátil que te deja hojar con facilidad clásicos atemporales como *El libro de los cantares*, *Chu Ci* y *Trescientos poemas Tang* directamente en la terminal. Para quienes aman la cultura china y la línea de comandos, es sin duda una herramienta que vale la pena explorar.

::: tip
Ejecuta `x hua` directamente para entrar en la pantalla de selección de clásicos
:::

## Empezar en un clic: un vistazo a los clásicos culturales chinos

La manera más sencilla cuando te encuentras con `x hua` por primera vez es ejecutarlo sin ningún parámetro:

```sh
x hua
```

![hua_1](/es/image/mod/hua_1.webp)

Tras la ejecución aparece una clara pantalla de selección de texto que enumera muchos títulos clásicos conocidos:

* `sj`: *El libro de los cantares* (Shijing)
* `cc`: *Chu Ci*
* `ts`: *Trescientos poemas Tang* (Tangshi sanbaishou)
* `sc`: *Trescientos ci Song* (Songci sanbaishou)
* `qjs`: *Poemas de mil familias* (Qianjiashi)
* `dx`: *Da Xue*
* `zy`: *La Doctrina del Equilibrio* (Zhongyong)
* `ly`: *Los Analectos* (Lunyu)
* `mz`: *Mencius* (Mengzi)
* `gwgz`: *Guwen Guanzhi*
* `caocao`: *Poemas de Cao Cao* (Caocao shiji)

Puedes usar las flechas arriba y abajo para navegar por la lista, y pulsar Enter para elegir el clásico correspondiente y entrar en su pantalla de lectura.

Una vez elegido el clásico que te interesa, como *Los Analectos*, pulsa Enter. A continuación entrarás en una potente pantalla interactiva de selección. Gracias a la integración de `fzf`, puedes hacer búsquedas difusas rápidas.
En esta pantalla:

::::ul
:::li Lado izquierdo
Muestra la lista de capítulos del clásico. Puedes escribir directamente palabras clave (como el autor "Li Bai" o el título "Pensamientos en una noche tranquila") para filtrar la lista en tiempo real
:::

:::li Lado derecho
Muestra de forma sincronizada una vista previa del contenido del capítulo que tienes bajo el cursor, así que puedes ojearlo deprisa antes de elegir y la búsqueda gana mucho en eficiencia
:::
::::

![hua_2](/es/image/mod/hua_2.webp)

Cuando encuentres el capítulo que quieres, pulsa Enter otra vez para confirmar.
El texto completo del capítulo se imprime completo y claro en tu terminal para que puedas saborearlo. Desde que eliges el clásico hasta que lees el texto completo, todo el proceso fluye sin saltos ni tropiezos.

![hua_3](/es/image/mod/hua_3.webp)

## Lleno de poesía: explorando los Trescientos poemas Tang

Si tienes un cariño especial por la poesía Tang y quieres acceder directamente a los *Trescientos poemas Tang*, `x hua` te ofrece un camino cómodo. Solo escribe:

```sh
x hua ts
```

![hua_4](/es/image/mod/hua_4.webp)

::: tip
Aquí `ts` es la abreviatura de `tangshi300` (Trescientos poemas Tang)
:::

Tras ejecutar el comando te saltas el menú principal y entras directamente en la pantalla de selección de capítulos de los *Trescientos poemas Tang*.

Puedes escribir palabras clave (títulos de poemas, nombres de autores o fragmentos de versos) para hacer búsquedas difusas, y `fzf` filtrará en tiempo real los resultados coincidentes. A la derecha suele haber una ventana de vista previa que muestra en tiempo real el contenido completo del poema seleccionado. Cuando encuentres el poema que buscas, pulsa Enter para leerlo entero en la terminal.

## El eco de los ci: saboreando los Trescientos ci Song

Igual que al consultar la poesía Tang, si quieres saborear la gracia y la audacia de los ci Song, usa este comando:

```sh
x hua sc
```

![hua_5](/es/image/mod/hua_5.webp)

`sc` es la abreviatura de `songci300` (Trescientos ci Song). De nuevo se abre una pantalla interactiva impulsada por `fzf`, que te deja hojar y buscar con eficacia entre las obras de los *Trescientos ci Song*.

La distribución y los métodos de uso de la pantalla son básicamente los mismos que en la de consulta de los *Trescientos poemas Tang*, e incluye información como las formas métricas, los autores y las vistas previas del contenido. Con una palabra clave localizas enseguida el "Río Grande que fluye hacia el este" de Su Shi o el "Buscando, buscando" de Li Qingzhao.

## Consejos avanzados: ajusta a tu gusto la experiencia de lectura

Cuando uses la pantalla interactiva de `fzf` (por ejemplo, al leer poesía Tang y Song), `x hua` ofrece además un consejo muy útil para optimizar tu experiencia de lectura:

::::ul
:::li `Ctrl-r`: cambia la disposición de la ventana de vista previa
Este atajo te permite alternar entre distintos modos de vista previa, por ejemplo mover la ventana de vista previa de la derecha abajo, u ocultarla un rato para prestar más atención a la propia lista. Resulta muy práctico según el tamaño de la ventana del terminal o tus preferencias personales
:::
::::

![hua_6](/es/image/mod/hua_6.webp)

`x hua` condensa los profundos clásicos chinos en la pequeña línea de comandos. Con la comodidad de las herramientas CLI modernas, leer y consultar literatura clásica resulta más eficiente y agradable que nunca. Ya quieras localizar un verso rápido o saborear un clásico de forma sistemática, `x hua` puede ser tu hábil asistente cultural. ¡Empieza ahora tu viaje cultural por la línea de comandos!

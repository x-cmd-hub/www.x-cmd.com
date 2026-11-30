---
url: /es/mod/aur/cookbook-1.md
---

# x aur - Tu asistente de AUR para Arch Linux

Arch Linux es conocido por su filosofía de diseño de «lanzamiento continuo» y «aportado por los usuarios», y el AUR (Arch User Repository) es el corazón de esa filosofía. El AUR alberga una enorme colección de paquetes aportados por la comunidad, que te permite acceder fácilmente a aplicaciones que no están en los repositorios oficiales. Sin embargo, buscar y listar paquetes del AUR en la terminal suele exigir consultas manuales y copiar y pegar nombres de paquetes: un proceso engorroso.

`x aur` está pensado para resolver esa molestia. Ofrece a los usuarios de Arch Linux una interfaz interactiva fluida y, combinado con `fzf`, permite filtrar y seleccionar paquetes de forma intuitiva. También ofrece funciones como ver el ranking de paquetes populares, que te ayudan a descubrir rápido aplicaciones de calidad y muy usadas.

## Inicio rápido: búsqueda interactiva de paquetes AUR

La forma más habitual e intuitiva de usar `x aur` es ejecutar el comando directamente: lanza una interfaz interactiva para buscar paquetes de forma difusa.

```sh
# Lanzar la interfaz de búsqueda interactiva
x aur
```

<!-- ![aur_app](/es/image/mod/aur.1.webp) -->

Este comando inicia la interfaz interactiva de fzf: a la izquierda ves la lista de paquetes y a la derecha la vista previa. Puedes hacer búsquedas difusas escribiendo palabras clave, moverte con las flechas arriba y abajo para elegir un paquete y pulsar Intro para confirmar.

## Ver los detalles de un paquete

Si ya sabes el nombre del paquete, usa el subcomando `info` para ver su información completa:

```sh
# Ver los detalles de x-cmd
x aur info x-cmd
```

<!-- ![aur_info](/es/image/mod/aur.2.webp) -->

Este comando muestra la información completa del paquete: nombre, versión, descripción, responsable, número de votos, puntuación de popularidad, fecha de la última actualización y otros datos clave. Con esta información decides si merece la pena instalarlo.

## Explorar listas de paquetes

El subcomando `ls` lista los paquetes del AUR, útil para verlos en bloque o procesarlos:

```sh
# Exportar en formato TSV para procesarlo fácilmente desde scripts
x aur ls --tsv
```

<!-- ![aur_ls](/es/image/mod/aur.3.webp) -->

La salida en formato TSV es especialmente adecuada para el análisis de datos o para integrarla con otras herramientas: puedes importar los resultados en una hoja de cálculo o seguir procesándolos.

## Descubrir paquetes populares

¿Quieres encontrar las aplicaciones más populares del AUR? Usa el subcomando `top` para ver el ranking de paquetes populares:

```sh
# Ver los 1000 paquetes más populares (por defecto)
x aur top

# Ver los 200 primeros
x aur top 200
```

<!-- ![aur_top](/es/image/mod/aur.4.webp) -->

Esta función es especialmente útil para descubrir aplicaciones de calidad: con los votos y la popularidad localizas enseguida los paquetes premium que la comunidad ha aprobado.

## Actualizar la base de datos local del AUR

Para que los resultados de búsqueda reflejen el estado más reciente del AUR, puedes actualizar la base de datos local a mano:

```sh
# Actualizar la lista de paquetes del AUR
x aur update
```

Cuando usas por primera vez la función de búsqueda de `x aur`, el sistema actualiza la base de datos automáticamente. Las siguientes consultas usan la caché local. Ejecuta este comando para refrescarla a mano si quieres la información más reciente.

## Más información

Visita nuestra página principal para saber más: https://x-cmd.com/mod/aur

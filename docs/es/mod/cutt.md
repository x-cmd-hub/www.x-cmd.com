---
url: /es/mod/cutt.md
---
# x cutt

imprimir en forma tabular usando datos de matriz

## Ejemplos

Seleccionar las filas 1-3 y la columna 2 de datos separados por espacios

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2
```

El comando `x ascii` envía una tabla TSV a la tubería. `x cutt --tab` selecciona las filas 100-N y las columnas 1, 3 y 6 hasta el final.

```sh
x ascii | x cutt --tab 100:-10 1,3,6:
```

Especificar dos puntos como delimitador con -d y seleccionar la columna 2 de todas las filas

```sh
printf 'a1:b1:c1
a2:b2:c2
' | x cutt -d : : 2
```

Generar los datos de la segunda columna de las filas 1 a 3 de los datos de matriz

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2

```

Generar los datos de la segunda columna de las filas 1 y 3 de los datos de matriz

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1,3 2

```

Usar --tab para forzar una salida separada por tabulaciones para datos TSV

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --tab : 1,3

```

Usar --normal para ignorar la detección de tabulaciones y forzar la división por espacios en blanco con salida separada por espacios

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --normal : 1,3

```

Usar -d para especificar un delimitador de dos puntos personalizado

```sh
printf 'a1:b1:c1\na2:b2:c2\na3:b3:c3\n' | x cutt -d : : 2

```

## Uso

```sh
x cutt [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Rango de filas [inicio:fin]. Inicio y fin son índices basados en 1. Usa un solo número para una sola fila. Un número negativo indica un desplazamiento desde el final del archivo (por ejemplo, -1 es la última fila y -2 la penúltima). Los rangos son inclusivos. |
| `#2` | Rango de columnas [inicio:fin]. Inicio y fin son índices basados en 1. Usa un solo número para una sola columna. Un número negativo indica un desplazamiento desde el final de la línea (por ejemplo, -1 es la última columna y -2 la penúltima). Los rangos son inclusivos. |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-d` |  | Especificar el carácter o cadena delimitadora que se usará para separar las columnas en los datos de entrada. Si se omite, el comando intenta detectar automáticamente el delimitador. |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--auto` | Modo predeterminado. Lee la primera línea de entrada; si contiene un carácter de tabulación (\t), tanto el separador de campos de entrada como el de salida se establecen en tabulador. En caso contrario, se recurre a la división por espacios en blanco predeterminada de AWK. |
| `--tab`, `--tsv` | Forzar el tabulador como separador de campos tanto para la entrada como para la salida. |
| `--normal` | Usar el separador de campos predeterminado de AWK. Los campos se dividen por espacios en blanco (espacios, tabuladores, etc.) y los campos de salida se unen con un solo espacio. No se realiza detección automática. |

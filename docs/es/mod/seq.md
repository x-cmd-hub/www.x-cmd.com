---
url: /es/mod/seq.md
---
# x seq

Genera secuencias numéricas con la misma funcionalidad que GNU seq, pero con una sintaxis de rango compacta separada por dos puntos (`start:step:end`) y la posibilidad de invocar comandos del shell o inyectar funciones para cada elemento.



Diferencias con GNU seq:
- Usa `:` como separador de rango — `x seq 1:10` en lugar de `seq 1 10`
- Admite invocación del shell — pasa una expresión de shell, el comando `eval` o el nombre de una función para procesar cada número
- Admite código awk en línea — escribe `{ ... }` para usar awk en la iteración y el procesamiento
- Bucle de shell puro por defecto — sin sobrecarga de procesos externos, ideal para rangos pequeños


::: tip
En modo awk, la variable de bucle es `e`. Escribe `{ print e ** 2; }` para imprimir cuadrados.
:::

::: tip
Usa el prefijo `awk` para pasar un programa awk completo con bloques BEGIN/END: `x seq awk 1:10 '...'`.
:::

::: tip
Sintaxis de rango: `end` → 1 hasta end; `start:end` → start hasta end (paso automático); `start:step:end` → control total.
:::

::: tip
Las secuencias descendentes se detectan automáticamente: `x seq 10:1` genera 10, 9, …, 1 (el paso pasa a -1).
:::

::: tip
Por defecto usa un bucle de shell puro (sin comando externo): evita la sobrecarga de arranque de procesos para rangos pequeños. Usa el modo awk `{ ... }` para conjuntos de datos grandes o procesamiento complejo.
:::

::: tip
La secuencia descendente se detecta automáticamente (p. ej., `x seq 10:1` genera de 10 a 1). GNU seq requiere un paso negativo explícito (`seq 10 -1 1`): `seq 10 1` no produce salida. BSD seq infiere la dirección igual que `x seq`.
:::


## Ejemplos

Imprime los números del 1 al 10 (igual que `seq 1 10`).

```sh
x seq 10
```

Imprime los números del 5 al 10.

```sh
x seq 5:10
```

Imprime los números del 10 al 1 en orden descendente (paso automático -1).

```sh
x seq 10:1
```

Imprime los números 0, 5, 10, …, 50 con paso 5.

```sh
x seq 0:5:50
```

Imprime los cuadrados del 1 al 10 usando código awk en línea.

```sh
x seq 1:10 '{ print e ** 2; }'
```

Imprime cuadrados usando una expresión aritmética del shell.

```sh
x seq 1:10 '"$((e**2))"'
```

Imprime los números 001 a 010 con relleno de ceros.

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

Usa una función del shell para procesar cada número.

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

Modo awk completo con bloque BEGIN: acumula A mientras itera.

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x seq awk](/es/mod/seq/awk.md) | Usa `x seq awk <range> '<awk-body>'` para ejecutar un programa awk completo. La iteración la gestiona internamente awk. El cuerpo de awk debe definir el cuerpo de una función `iter(e)` (por defecto: `{ print e; }`). También puedes incluir bloques BEGIN/END para la preparación y el cierre. |

---
url: /es/mod/btop.md
---
# x btop

btop (https://github.com/aristocratos/btop) es un monitor de recursos que muestra

el uso y las estadísticas del procesador, la memoria, los discos, la red y los procesos.

Este módulo prioriza el uso del comando btop local. Si no está disponible,

lo descargará y ejecutará mediante pixi (Linux/macOS) sin instalación,

de modo que tu entorno no se vea afectado. En Windows se instala mediante scoop.



Características clave para el análisis de memoria:
- Preset 1: Vista centrada en procesos con memoria detallada por proceso
- Filtrado interactivo: Filtrar procesos por nombre o PID
- Ordenar por memoria: Pulsa 'm' para ordenar por uso de memoria
- Atajos de teclado: 'p' / 'Shift+p' para recorrer 4 vistas predefinidas
- Panel de ayuda: Pulsa '?' para ver todos los atajos de teclado


::: tip 【Cambio rápido entre vistas predefinidas de btop】
btop ofrece 4 vistas predefinidas, que se cambian así:


1. Iniciar con vista predefinida: x btop -p &lt;num&gt;

   -p 0: Vista predeterminada (todos los recursos)

   -p 1: Vista centrada en procesos (ideal para analizar memoria)

   -p 2: Vista centrada en CPU

   -p 3: Vista centrada en red


2. Cambio en tiempo de ejecución:
   - Pulsa 'p': siguiente vista
   - Pulsa 'Shift+p': vista anterior



【Buenas prácticas para el análisis de memoria】


1. Inicia con: x btop -p 1 (vista centrada en procesos)
2. Pulsa 'm' para ordenar por uso de memoria
3. Filtra por nombre de proceso (p. ej., 'chrome')
4. Pulsa '?' para ver más atajos



Atajos habituales:

  m     - Ordenar por memoria

  c     - Ordenar por CPU

  n     - Ordenar por nombre de proceso

  /     - Filtro de búsqueda

  f     - Congelar actualizaciones

  ?     - Panel de ayuda

  q     - Salir
:::


## Ejemplos

Iniciar btop para ver los recursos del sistema en tiempo real

```sh
x btop
```

Iniciar con la vista centrada en procesos (la mejor para analizar memoria)

```sh
x btop -p 1
```

Mostrar la ayuda de btop

```sh
x btop -- -h
```

Iniciar con la vista predefinida centrada en CPU

```sh
x btop -- --preset 2
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x btop --](/es/mod/btop/--.md) | Ejecutar directamente el comando 'btop' |

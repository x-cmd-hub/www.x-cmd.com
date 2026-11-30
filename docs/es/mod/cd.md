---
url: /es/mod/cd.md
---
# x cd

Este módulo es una versión mejorada del comando `cd`, implementado usando Posix shell, awk y find.


::: tip
El entorno interactivo tiene un alias predeterminado configurado como `alias c='x cd'`
:::


## Ejemplos

Cambiar de directorio, equivalente al comando `cd ~/.x-cmd.root`

```sh
c ~/.x-cmd.root
```

Cambiar al directorio /bin, listar el contenido del directorio y luego volver al directorio original.

```sh
c /bin ls
```

Volver al directorio anterior, equivalente al comando `cd -`

```sh
c -
```

Abrir la aplicación interactiva para buscar la ruta del historial y saltar a ella, equivalente al comando `c ,`

```sh
c
```

Buscar rutas coincidentes en el historial según la palabra clave y saltar a ellas

```sh
c ,[keyword]
```

Volver al directorio padre que coincide con la palabra clave

```sh
c -b [keyword]
```

Buscar y saltar al subdirectorio que coincide con la palabra clave

```sh
c -f [keyword]
```

Usar alias de rutas

```sh
c :<relm name>/src
```

Listar los alias de rutas configurados

```sh
c -r ls
```

Ejecutar el comando `ls -lah` dentro del directorio especificado (sin cambiar el directorio actual).

```sh
c ~/.x-cmd.root ls -lah
```

Abrir el directorio padre de forma interactiva y seleccionar a dónde saltar

```sh
c ...
```

El sistema admite abreviaturas de ruta. Puede buscar rutas en el formato `/u[word]/b[word]` y el sistema le redirigirá en consecuencia.

```sh
c /u/b
```
## Introducción



`x cd` está pensado para mejorar el comando `cd`, de modo que es una **versión mejorada del comando `cd`**. Implementado con shell POSIX y awk, ofrece una experiencia más cómoda al cambiar de ruta y funciones avanzadas muy potentes, como localizar deprisa los directorios que más usas a partir del historial o asignar alias de ruta a directorios frecuentes. Solo depende de `grep` y `find`, así que funciona por completo incluso en entornos busybox mínimos.



:::info

Dado que `cd` se usa a menudo, al cargar x-cmd se define un alias para `x cd` con `alias c='x cd'`, de modo que basta con escribir `c` en lugar de `x cd`.

:::



## Cinco mejoras para moverte por las rutas



### 1. Directorios del historial -- Los que más usas


- En un entorno interactivo (no al ejecutar scripts), el módulo `cd` registra los directorios de tu historial y ofrece sugerencias de salto rápido a partir de ellos.
- Ejecutar simplemente el comando `c` abre una lista interactiva de los directorios del historial, donde es fácil y cómodo elegir el directorio al que quieres ir.
- La lista de directorios del historial se guarda localmente y **solo registra por defecto los últimos 500 directorios distintos** -- en la práctica, 500 entradas sobran para el uso normal (a mí me bastan 300). Demasiadas entradas pueden perjudicar la experiencia interactiva y la velocidad.
- `c ,{keyword}` busca en los directorios recientes de tu historial los que contengan `{keyword}`. Si solo coincide un directorio, salta directamente a él; si coinciden varios, el módulo `cd` te ofrece una lista interactiva para que elijas.



### 2. Relm -- Alias de directorio


- `c --relm set {alias} {directory}`: te permite asignar un alias a un directorio concreto para saltar hasta él rápidamente.
- `c :{alias}`: salta al directorio asociado al alias. El módulo `cd` llama **relm** a un directorio que tiene un alias, y te permite saltar al **relm** o a cualquier subdirectorio suyo; por ejemplo, `c :desk/src` salta al directorio src que hay dentro del escritorio del usuario actual.


- Según las características del sistema, el módulo `cd` ya define alias para los directorios más usados, por ejemplo:
  - `c :desk`: el directorio del escritorio del usuario actual;
  - `c :down`: el directorio de descargas del usuario;
  - `c :`: el directorio desde el que la shell cargó x-cmd -- muy útil en las terminales de los IDE; por ejemplo, si abres una terminal en VS Code, esta se inicializa en la raíz del proyecto, y con `c :` vuelves allí de un vistazo;
  - `c :git`: si el directorio actual está dentro de una carpeta gestionada por git, salta al directorio .git de la raíz de esa carpeta;
  - y muchos más, que puedes consultar con el comando `c --relm`.



### 3. Volver atrás -- Backward


- `c -b [keyword]`: sirve para retroceder a un directorio padre. Similar al comando `c ,{keyword}`, pero limita el alcance del salto a todos los directorios padre del actual, útil cuando la ruta actual es larga y difícil de identificar.
- `c ...`: una versión más interactiva del comando `c -b`, que además ofrece una vista previa de los directorios.
- `c .../{keyword}`: alias del comando `c -b [keyword]`.



### 4. Funciones experimentales


1. **Exploración hacia adelante**:
    - **Alcance previsto**: todos los subdirectorios del directorio actual y de los dos niveles siguientes.
    - **Motivo del estado experimental**: esta función se apoya en `find`, que puede provocar tirones en el uso interactivo cuando hay muchos archivos en el directorio. Por eso el `maxdepth` de `find` está fijado en 3. En próximas actualizaciones del módulo `cd` se seguirá optimizando.




2. **Exploración por abreviaturas**:
    - **Idea**: puedes usar abreviaturas de ruta como `c /u/b`, `c /usr/b` y `c /u/bin` para saltar al directorio `/usr/bin`.
    - **Proceso**: en el comando `c /u/b`, si no se encuentra la ruta `/u/b`, el módulo `cd` busca rutas con el formato `/u[word]/b[word]` (por ejemplo `/usr/bin`). Si solo coincide una ruta, salta directamente a ella; si coinciden varias, el módulo ofrece una lista interactiva para que elijas.


3. **Ejecutar comandos o scripts en un directorio concreto**:
    - **Idea**: ejecutar deprisa comandos o scripts en un directorio concreto sin cambiar el directorio actual.
    - Formato del comando: `c {folder} [command]` o `c [option] [,|:][keyword] [command]`, por ejemplo:
      - `c ~/.x-cmd.root ls -lah`: equivale al comando `( cd "~/.x-cmd.root"; ls -lah)`.
      - `c :work vim .`: te abre cómodamente con `vim` un directorio de trabajo de uso frecuente.



### 5. Sobre ordenar los directorios del historial: LRU en lugar de LFU



En resumen, el módulo `cd` supone que los directorios del historial se usan a menudo y adopta la estrategia **LRU (Least Recently Used)**: solo registra cuando cambias de directorio con los comandos `x cd` o `c`, y guarda hasta 500 registros con los que genera la lista de candidatos de directorio.



A diferencia de `z` y `autojump`, el módulo `cd` no ordena por frecuencia (popularidad), sino solo por el uso más reciente. Las consideraciones principales son:
1. Filosofía de diseño:
    1. Si coinciden varios resultados, conviene que el usuario refine los criterios de búsqueda para filtrar el resultado buscado, en lugar de calcular o adivinar el resultado final.
    2. Creemos que presentar varios resultados uno al lado del otro, cuando el orden no importa, no es peor que ordenar por "uso más reciente" en lugar de por "frecuencia de uso".
2. Consideraciones de rendimiento:
    1. **No queremos introducir demasiada complejidad computacional**; el módulo `cd` debería **funcionar bien en entornos con potencia de cálculo limitada**.
    2. La actual **estrategia LRU requiere muy poco cálculo**.
3. No estamos seguros de si conviene introducir una indexación externa de archivos más compleja (dependencias de archivos) y un diseño más elaborado (bugs adicionales), y, sobre todo, esto tiene implicaciones de privacidad.
4. Por ahora no podemos determinar con claridad la posición final del módulo `cd`, ni si introducir estrategias de ordenación más avanzadas aportaría beneficios, así que preferimos una implementación más simple y fiable.



Creemos que combinar el historial, la estrategia LRU y la búsqueda interactiva dará resultados satisfactorios. Aun así, el equipo de x-cmd seguirá analizando con cuidado los escenarios reales de uso y explorando diseños más amigables en el futuro.

## Uso

```sh
x cd [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cd -b](/es/mod/cd/-b.md) | Volver al directorio padre |
| [x cd -f](/es/mod/cd/-f.md) | Buscar y saltar a un subdirectorio |
| [x cd --history](/es/mod/cd/--history.md) | Gestión del historial |
| [x cd --relm](/es/mod/cd/--relm.md) | Gestión de relm |

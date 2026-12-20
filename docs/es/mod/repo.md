---
url: /es/mod/repo.md
---
# x repo

Unificar las rutas de clonación de repositorios de código para agentes de IA (por defecto ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, compartido entre agentes)


::: tip
A menos que el usuario indique lo contrario o rija una convención existente, coloca los nuevos clones en la disposición predeterminada: esto permite la reutilización entre agentes, la detección mediante `x repo` y la futura aceleración por sincronización o caché compartida.
:::

::: tip
Sin indicador de formato, la terminal interactiva abre la aplicación csv; una tubería o redirección genera TSV.
:::

::: tip
El bare guarda el estado remoto (refs/remotes/origin/*), los worktrees el estado local (refs/heads/*); update hace fetch al primero, adelanta cada worktree y sube su rama al remoto; si un worktree tiene cambios locales se pregunta antes de subir (sin terminal se omite y se informa).
:::

::: tip
Abrir en tmux: `x repo t <id>` o `x tmux repo <id>`. La sesión se llama `<provider>/<owner>/<name>` (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## Ejemplos

Predeterminado: resolver y luego cambiar al repositorio local; se clona si falta

```sh
x repo x-bash/repo
```

Ejemplo: listar todos los repositorios clonados

```sh
x repo ls
```

Rutas sin procesar: formato provider/org/repo, adecuado para scripts

```sh
x repo ls --raw
```

Formato TSV: con cabeceras, adecuado para tuberías y awk

```sh
x repo ls --tsv
```

Formato CSV: adecuado para hojas de cálculo e importación de bases de datos

```sh
x repo ls --csv
```

Resolver owner/name a la ruta local (owner contiene sh, name contiene re)

```sh
x repo which sh/re
```

which en modo difuso: una / inicial se resuelve mediante fuzzywhich

```sh
x repo which /sh/re
```

which en modo wt: @&lt;wtname&gt; se resuelve directamente a la ruta del worktree (wtname puede ser rama / etiqueta / SHA / nombre de agente / id de incidencia)

```sh
x repo which x-bash/repo@feat~auth
```

cd explícito: equivale al valor predeterminado x repo &lt;name&gt;

```sh
x repo cd x-bash/repo
```

abreviatura de fresh: resolver y luego abrir en el editor fresh

```sh
x repo fe x-bash/repo
```

abreviatura de code: resolver y luego abrir en vscode; se clona si falta

```sh
x repo c x-bash/repo
```

abreviatura de tmux: abrir (o crear) la sesión :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

Lote: resolver cada id y clonarlo o actualizarlo por turno

```sh
x repo update x-bash/repo x-bash/brew
```

Preparación del espacio de trabajo multirrepositorio: clonar o actualizar cada id e imprimir las rutas resueltas para referencias ../&lt;sibling&gt;

```sh
x repo prepare x-bash/repo x-bash/wsl
```

Tarjeta de puntuación del repositorio: 1 GraphQL (con 16 recuentos de búsqueda aliaseados) + 1 REST /stats/commit_activity, emite las secciones about/timeline/popularity/language/recent, totalmente basado en API: no toca el clon local

```sh
x repo card x-cmd/install
```

Tarjeta más recuento de líneas: añade la tabla CODE de loc tras la tarjeta (clona o actualiza el repositorio)

```sh
x repo card --verbose jqlang/jq
```

Recuento de líneas: clonar o actualizar y luego contar con tokei; muestra código/comentarios/blancos/archivos por idioma ordenados por código

```sh
x repo loc jqlang/jq
```

Forma predeterminada: crear o adjuntar un worktree en la rama feat/auth (nueva rama desde HEAD si no existe, en otro caso se adjunta)

```sh
x repo wt x-bash/repo feat/auth
```

Listar todos los worktrees del repositorio (bare + wt predeterminado + adicionales)

```sh
x repo wt ls x-bash/repo
```

Eliminación ordenada (git worktree remove; el registro worktrees/ del bare se mantiene sincronizado)

```sh
x repo wt rm x-bash/repo feat/auth
```

Reutilizar una ruta de wt: x repo which &lt;id&gt;@&lt;wtname&gt; se resuelve directamente al worktree

```sh
x repo which x-bash/repo@feat~auth
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo ls](/es/mod/repo/ls.md) | Listar todos los repositorios de código clonados |
| [x repo which](/es/mod/repo/which.md) | Resolver owner/name o provider/owner/name a una ruta de clonación local (un / inicial usa fuzzywhich para la búsqueda difusa) |
| [x repo cd](/es/mod/repo/cd.md) | Resolver y luego cambiar a la ruta del repositorio local (se clona si falta) |
| [x repo fresh](/es/mod/repo/fresh.md) | Resolver y luego abrir el repositorio local en el editor fresh |
| [x repo code](/es/mod/repo/code.md) | Resolver y luego abrir el repositorio local en vscode (se clona si falta) |
| [x repo tmux](/es/mod/repo/tmux.md) | Resolver y luego abrir una sesión de tmux (la nomenclatura sigue x tmux repo; ver el consejo) |
| [x repo update](/es/mod/repo/update.md) | Resolver cada id; si existe un clon local, actualizar todos los worktrees y subir su rama al remoto, en caso contrario clonar; acepta varios id |
| [x repo prepare](/es/mod/repo/prepare.md) | Preparar un espacio de trabajo local multirrepositorio; clonar o actualizar cada id e imprimir las rutas resueltas |
| [x repo card](/es/mod/repo/card.md) | Emitir una tarjeta de puntuación del repositorio: 1 GraphQL (con 24 recuentos de búsqueda aliaseados y totales históricos) + 1 REST /stats/commit_activity, --auto por defecto (tabla en TTY / YAML en tubería), solo API, no toca el clon local |
| [x repo starhistory](/es/mod/repo/starhistory.md) | Emite un TSV con el historial de estrellas (date	count) en TTY y lo añade a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv |
| [x repo pulse](/es/mod/repo/pulse.md) | Emite un TSV de instantánea de métricas de 9 columnas (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) en 53 fechas de agrupación históricas (10 anuales + 12 mensuales + 31 diarias) en TTY y lo añade a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv |
| [x repo init](/es/mod/repo/init.md) | Lleva un bare de sin inicializar a inicializado: crea el bare si falta (clona el remoto si está disponible, si no crea uno local), genera un README mínimo, hace commit, lo envía a main y luego adjunta el worktree predeterminado |
| [x repo rm](/es/mod/repo/rm.md) | Elimina un repositorio: quita todos los worktrees con git worktree remove y luego el bare (peligroso: el bare guarda la única copia de los commits) |
| [x repo loc](/es/mod/repo/loc.md) | Contar las líneas de código del clon local (tokei) |
| [x repo wt](/es/mod/repo/wt.md) | Gestionar worktrees: crear o adjuntar (predeterminado), crear explícitamente, listar (ls), eliminar (rm); una envoltura fina solo de worktree, no hace fetch ni merge |

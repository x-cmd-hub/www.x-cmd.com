---
url: /es/mod/eget.md
---
# x eget

Descarga e instala binarios precompilados desde GitHub/GitLab/Codeberg Releases (inspirado en zyedidia/eget); `x eget use <name>` instala en ~/.local/bin en un solo paso y, para proyectos conocidos, un nombre simple (p. ej. `x eget use jq`) se completa automáticamente con el repositorio de origen mediante la base de datos de x install; admite GHPROXY para acelerar las descargas de GitHub; si la descarga es lenta, se redirige automáticamente al alojamiento eget de x-cmd (sigue funcionando en la región de China).


::: tip
Reimplementación en shell puro, 100 % compatible con la CLI de zyedidia/eget (inactivo). Licencia MIT.
:::

::: tip
Recomendado: `x eget use [owner/]<repo>`: descarga desde el Release oficial e instala en ~/.local/bin (x-cmd añade ~/.local/bin al PATH automáticamente).
:::

::: tip La compleción por nombre simple (p. ej. `x eget use jq` → jqlang/jq) se basa en la base de datos de x install.
La base de datos existe únicamente para asociar de forma práctica nombres de proyectos comunes con sus repositorios de origen; **no constituye una recomendación ni una revisión de seguridad** de los propios proyectos. Evalúa la confianza antes de instalar.

Consulta https://x-cmd.com/install o ejecuta `x i` para navegar de forma interactiva.

Si eres el autor del proyecto y quieres incluirlo en la base de datos, consulta https://x-cmd.com/install/submit.
:::

::: tip Compatibilidad con varios forges: GitHub, GitLab, Codeberg. Usa nombres cortos gh:/gl:/cb: para especificarlo.
Por ejemplo, x eget gl:owner/repo descarga desde GitLab. Gitee no es compatible (requiere inicio de sesión).
:::

::: tip
x eget descarga directamente del repositorio del autor: todas las versiones disponibles bajo demanda. x pkg es el canal estable seleccionados de x-cmd y solo publica versiones verificadas.
:::

::: tip
Los desarrolladores empaquetan y publican en las releases siguiendo las convenciones de nombres; los usuarios descargan al instante con x eget y ejecutan al instante con x eget snap.
:::

::: tip Cuando una descarga sufre problemas de velocidad (notablemente en la región de China), x-cmd la redirige automáticamente
through su alojamiento eget para completarla: es una función, no una configuración, no hay nada que ajustar, así que `x eget`

simplemente funciona en cualquier red. El motivo del cambio se indica en el registro (p. ej. `stalled (connection too slow)`);

se desactiva con --no-mirror.
:::

::: tip Si usas tu propio ghproxy o el alojamiento eget de x-cmd anterior, solo se redirige la descarga del asset:
api.github.com siempre se mantiene directo. Las descargas de GitHub se verifican con SHA-256 de forma predeterminada, con el digest

obtenido directamente de api.github.com y nunca a través de ningún alojamiento, por lo que el checksum sigue siendo fiable y

puede verificar el asset alojado, garantizando la integridad y la seguridad de la descarga. Las API de releases de GitLab / Codeberg

no tienen campo digest, por lo que esos enlaces omiten la verificación en silencio; usa --no-verify para desactivarla.
:::

::: tip Cómo se evitan los límites de peticiones en api.github.com (60 req/hr sin autenticar). Cadena de tokens: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token`: los usuarios con la CLI `gh` configurada obtienen automáticamente la cuota autenticada de 5000/hr, sin exportar variables de entorno.

Si no hay token disponible (o la autenticación sigue limitada), recurrimos a raspar el HTML de la página de releases de GitHub

(`expanded_assets/<tag>`) para obtener los enlaces de los assets: esa ruta apenas se limita. En la práctica rara vez se alcanza un límite.

En escenarios de CI/cumplimiento, define `EGET_NO_GH_AUTH_TOKEN=1` para desactivar la búsqueda automática de `gh auth token`: solo se respetan las variables de entorno explícitas.
:::

::: info Variable de entorno `___X_CMD_GHPROXY_ENDPOINT`: enruta las descargas lentas de GitHub a través de un proxy. Solo afecta a las descargas de assets de github.com; api.github.com y otros forges (gitlab / codeberg) no se ven afectados.
Se detectan automáticamente dos formas de endpoint:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

Las barras finales se normalizan. Una vez definido, afecta tanto a `x eget` como a `x eget snap`; el registro de descarga imprime `Using GHPROXY: ...`.
:::


## Ejemplos

Instalar en ~/.local/bin (recomendado)

```sh
x eget use fzf
```

Eliminar un binario instalado con use

```sh
x eget unuse fzf
```

Descargar y ejecutar al instante, sin instalar en PATH (como npx)

```sh
x eget snap fzf -- --version
```

Explorar todos los paquetes instalables con eget indexados por x install (~800+)

```sh
x eget ls
```

Listar todas las versiones de un repositorio

```sh
x eget ls fzf
```

eget original: descargar el binario predeterminado en el directorio actual

```sh
x eget BurntSushi/ripgrep
```

eget original: descargar en un directorio específico

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

eget original: descargar una versión concreta

```sh
x eget --tag v2.42.1 cli/cli
```

eget original: descarga multiplataforma

```sh
x eget --system linux/amd64 cli/cli
```

eget original: descargar mediante una URL

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

eget original: descargar desde GitLab usando un nombre corto

```sh
x eget gl:owner/repo
```

Lee el JSON de la release desde una tubería y etiqueta cada asset con su etiqueta fit

```sh
< release.json x eget classify --tsv
```

Encadena el JSON de assets directamente a classify; obtén la lista fit con sha256/sig adjuntos

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x eget download](/es/mod/eget/download.md) | Descargar e instalar el binario: es el comportamiento por defecto; se puede omitir el subcomando (`x eget <repo>`) |
| [x eget snap](/es/mod/eget/snap.md) | Descargar y ejecutar al instante sin instalar en PATH; como npx |
| [x eget use](/es/mod/eget/use.md) | Instalar el binario en ~/.local/bin |
| [x eget unuse](/es/mod/eget/unuse.md) | Eliminar el binario instalado con use |
| [x eget usels](/es/mod/eget/usels.md) | Listar todos los registros instalados con use (owner/repo y nombre del binario), TSV con encabezado |
| [x eget upgrade](/es/mod/eget/upgrade.md) | Actualizar los binarios instalados con use a la última release (la caché snap implica que 'use' repetido no actualiza automáticamente) |
| [x eget which](/es/mod/eget/which.md) | Encontrar la ruta completa de un binario almacenado en caché snap (sin extraer, sin descargar: solo devuelve la ruta en caché) |
| [x eget ls](/es/mod/eget/ls.md) | Sin argumentos, listar todos los paquetes instalables con eget desde la base de datos de x install; con un repo, listar sus releases o los artefactos de un release concreto |
| [x eget fit](/es/mod/eget/fit.md) | Enrutamiento al mejor asset por ranura (platform/* + runtime/*) |
| [x eget assetfit](/es/mod/eget/assetfit.md) | Vista por asset: etiqueta cada asset con su etiqueta fit |
| [x eget lsasset](/es/mod/eget/lsasset.md) | Imprimir los assets de un release como JSON unificado (sin canalización de selección de assets) |
| [x eget resolve](/es/mod/eget/resolve.md) | Resolver el asset con mejor coincidencia sin descargarlo |
| [x eget lsassetmap](/es/mod/eget/lsassetmap.md) | Imprimir el mejor candidato de cada plataforma como TSV (diagnóstico independiente: no cambia la selección de descarga) |
| [x eget extract](/es/mod/eget/extract.md) | Extraer el binario de un archivo local |
| [x eget cache](/es/mod/eget/cache.md) | Gestión unificada de las cachés de eget (archivos raw + binarios snap extraídos) |
| [x eget rate](/es/mod/eget/rate.md) | Mostrar el límite de tasa de la API de GitHub |
| [x eget html](/es/mod/eget/html.md) | Extraer el HTML de la página de releases de GitHub para obtener información de la release (alternativa cuando la API está limitada) |
| [x eget detect-test](/es/mod/eget/detect-test.md) | Ejecutar el algoritmo de puntuación con salida detallada, sin descargar |
| [x eget detect-scoring2](/es/mod/eget/detect-scoring2.md) | Ejecutar BISCORING (puntuación bidireccional entre plataformas): solo cuenta los assets diseñados para la plataforma objetivo y rechaza los fallbacks con conflicto duro |
| [x eget detect-orig](/es/mod/eget/detect-orig.md) | Ejecutar el algoritmo original de tier matching (estilo zyedidia/eget), sin descarga |
| [x eget parse](/es/mod/eget/parse.md) | Lee el JSON del release desde stdin y emite una fila por asset (operador solo-stdin) |
| [x eget classify](/es/mod/eget/classify.md) | Lee el JSON del release desde stdin y etiqueta cada asset con su fit (operador solo-stdin) |

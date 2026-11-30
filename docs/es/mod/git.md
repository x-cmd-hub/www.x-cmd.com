---
url: /es/mod/git.md
---
# x git

Módulo mejorado para el sistema de control de versiones distribuido Git.

Proporciona funciones mejoradas de gestión de ramas, gestión de configuración,

gestión de repositorios parciales, operaciones de sincronización e integración con

plataformas GitHub/GitLab.



**Características clave:**
- Clonado rápido: admite los atajos :gh/:gt/:gl y autocompletado del propietario
- Mejoras de ramas: crear, copiar y eliminar ramas rápidamente
- Repositorio parcial: gestión de sparse-checkout para repositorios grandes
- Operaciones por lotes: ejecutar push/pull/track en varios repositorios
- Proveedores de servicios: configuración de proxy optimizada para la red de China


::: tip **Atajos de clonado:**
- `x git clone :gh/user/repo` → Clonar un repositorio de GitHub
- `x git clone :gt/user/repo` → Clonar un repositorio de Gitee
- `x git clone repo` → Clonar con el propietario predeterminado



**cl frente a clone:**
- `cl`: clonado ligero, omite los archivos grandes de LFS, ideal para explorar rápidamente
- `clone`: clonado completo con todas las opciones, aplica gitconfig automáticamente tras clonar



**Atajos habituales:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = comando de commit mejorado
- `x git pp` = `git pull && git push`
:::


## Ejemplos

Ejemplo: clonar un repositorio de GitHub (con el atajo :gh)

```sh
x git clone :gh/x-cmd/x-cmd
```

Ejemplo: clonar un repositorio de Gitee (con el atajo :gt)

```sh
x git clone :gt/x-cmd/x-cmd
```

Ejemplo: clonación ligera, omite los archivos grandes de LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

Ejemplo: mostrar el estado del árbol de trabajo

```sh
x git status
```

Ejemplo: añadir todos los archivos y confirmar

```sh
x git a && x git ac 'fix: bug'
```

Ejemplo: listar todas las ramas

```sh
x git branch ls
```

Ejemplo: clonación dispersa, solo descarga el directorio de nivel superior

```sh
x git part clone :gh/x-cmd/x-cmd
```

Ejemplo: configurar un proxy para optimizar la red de China

```sh
x git sp setup localhost:9999
```
## Introducción



El módulo git se apoya en el comando git y busca ofrecer funciones mejoradas que mejoren la experiencia de usar git en la línea de comandos.


- **Compatibilidad**: el módulo git hereda la forma de uso del comando git, lo que garantiza la compatibilidad con el sistema de comandos git nativo.
- **Comodidad**: ofrece comandos encapsulados adicionales, diseñados pensando en que sean sencillos y legibles, y los combina con el completado de la terminal interactiva, de modo que puedas realizar con facilidad las operaciones complejas habituales y consultar información.

## Uso

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende el comando `git` y sus opciones |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | ejecutar como si git se hubiera iniciado en la ruta indicada |
| `-c` &lt;name=value&gt; |  | pasar parámetros de configuración al comando |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--paginate`, `-p` | enviar la salida a un paginador |
| `--no-pager`, `-P` | no enviar la salida a un paginador |
| `--no-replace-objects` | no usar referencias de reemplazo para sustituir objetos de git |
| `--bare` | usar $PWD como repositorio |
| `--version` | mostrar la información de versión |
| `--man-path` | imprimir el manpath de las páginas de manual de esta versión de Git y salir |
| `--info-path` | imprimir la ruta donde están instalados los archivos info y salir |
| `--help`, `-h` | mostrar el mensaje de ayuda |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x git sp](/es/mod/git/sp.md) | Principalmente para optimizar el acceso a Bitbucket, Codeberg, GitHub y GitLab en China, incluidos los nombres cortos y la configuración de proxies |
| [x git b](/es/mod/git/b.md) | Gestor de ramas mejorado |
| [x git cfg](/es/mod/git/cfg.md) | gestor de configuración de git |
| [x git part](/es/mod/git/part.md) | gestión de repositorios parciales |
| [x git si](/es/mod/git/si.md) | confirmar y subir |
| [x git ci](/es/mod/git/ci.md) | registrar los cambios en el repositorio con un mensaje de commit generado por IA opcional |
| [x git co](/es/mod/git/co.md) | Cambiar de rama o restaurar archivos del árbol de trabajo |
| [x git cl](/es/mod/git/cl.md) | Clonación ligera, omite los archivos grandes de LFS (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/es/mod/git/clone.md) | Clonación completa con todas las opciones, aplica gitconfig tras clonar |
| [x git a](/es/mod/git/a.md) | alias abreviado de `git add`. Añade el contenido de los archivos al índice |
| [x git ac](/es/mod/git/ac.md) | alias abreviado de `git add . && git commit -m` |
| [x git ss](/es/mod/git/ss.md) | alias abreviado de `git status -s`. Muestra el estado del árbol de trabajo en formato corto |
| [x git s](/es/mod/git/s.md) | mostrar el estado del árbol de trabajo (subcomando predeterminado) |
| [x git sm](/es/mod/git/sm.md) | alias abreviado de `git submodule`. Inicializa, actualiza o inspecciona submódulos |
| [x git st](/es/mod/git/st.md) | alias abreviado de `git subtree`. Gestor de referencias de subárboles |
| [x git pullr](/es/mod/git/pullr.md) | actualizar el repositorio local para mantenerlo sincronizado con el remoto |
| [x git pushr](/es/mod/git/pushr.md) | enviar los cambios del repositorio local al repositorio remoto especificado |
| [x git sy](/es/mod/git/sy.md) | acción de sincronización de git |
| [x git last](/es/mod/git/last.md) | mostrar la información de registro más reciente |
| [x git unadd](/es/mod/git/unadd.md) | restablecer el HEAD actual al estado indicado |
| [x git is](/es/mod/git/is.md) | evaluar el estado de git |
| [x git meta](/es/mod/git/meta.md) | obtenedor de metainformación de git |
| [x git rootout](/es/mod/git/rootout.md) | eliminar el archivo especificado y todo su historial de git |
| [x git track](/es/mod/git/track.md) | seguir y conectar una rama remota |
| [x git update](/es/mod/git/update.md) | obtener o clonar el repositorio remoto |
| [x git backup](/es/mod/git/backup.md) | copia de seguridad del repositorio actual en otro |
| [x git all](/es/mod/git/all.md) | operaciones por lotes de git |
| [x git pupu](/es/mod/git/pupu.md) | git pull y git push |
| [x git push](/es/mod/git/push.md) | enviar la rama |
| [x git pull](/es/mod/git/pull.md) | extraer la rama actual |
| [x git c](/es/mod/git/c.md) | gestión de colaboradores del repositorio actual |
| [x git i](/es/mod/git/i.md) | gestión de incidencias del repositorio actual |
| [x git pr](/es/mod/git/pr.md) | gestión de PR del repositorio actual |
| [x git info](/es/mod/git/info.md) | ver la información del repositorio actual |
| [x git lz](/es/mod/git/lz.md) | usar la interfaz gráfica de lazygit para confirmar, fusionar, enviar, ver o cambiar de rama |

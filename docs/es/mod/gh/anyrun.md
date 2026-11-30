---
url: /es/mod/gh/anyrun.md
---
# x gh anyrun

Ejecutor de scripts sin servidor mediante GitHub Actions


::: info Primer paso (una vez por repositorio): `x gh anyrun init -r <owner/repo>`
Sube el workflow al repositorio; debes hacer esto antes del primer `run`.
:::

::: info Los scripts locales se ejecutan según su extensión: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
Usa `--` antes de los comandos en línea. `run` espera e imprime `output.log`; usa `wait` solo con un ID de ejecución.

Vuelve a ejecutar `init` después de actualizar la plantilla del workflow.
:::

::: tip Útil para tareas puntuales, comprobaciones de red salientes o scripts que prefieras no ejecutar localmente.
El runner es ubuntu-latest con bash, python3 y bun; instala cualquier otra cosa dentro de tu script.
:::


## Ejemplos

Ejemplo: configuración única del workflow para un repositorio

```sh
x gh anyrun init -r <owner/repo>
```

Ejemplo: ejecutar un comando de shell en línea e imprimir la salida

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Ejemplo: ejecutar una tubería en un runner de Ubuntu limpio

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Ejemplo: subir y ejecutar un script de shell local

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Ejemplo: ejecutar un script de Python local con python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Ejemplo: ejecutar un archivo TypeScript local con bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Escenario: ejecutar usando el workflow de la rama dev

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

Escenario: esperar una ejecución separada e imprimir la salida

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | Inicializa el flujo de trabajo de anyrun en el repositorio |
| [x gh anyrun run](#x-gh-anyrun-run) | Ejecutar un script en GitHub Actions |
| [x gh anyrun wait](#x-gh-anyrun-wait) | Esperar a que finalice una ejecución del workflow |


### x gh anyrun init

Inicializa el flujo de trabajo de anyrun en el repositorio



::: info Sube `.github/workflows/x-cmd-gh-anyrun.yml` al repositorio de destino.
Cada repositorio solo necesita esto una vez; vuelve a ejecutar `init` tras actualizar la plantilla de workflow en x-cmd.
:::


- **Ejemplos**:

Ejemplo: configuración única para un repositorio

```sh
x gh anyrun init -r <owner/repo>
```

Ejemplo: subir el workflow a una rama concreta

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

Escenario: volver a subir tras actualizar la plantilla de workflow de anyrun

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **Uso**:

```sh
x gh anyrun init
```

### x gh anyrun run

Ejecutar un script en GitHub Actions



::: info Primer paso (una vez por repositorio): `x gh anyrun init -r <owner/repo>`
Necesario antes de la primera `run` en ese repositorio.
:::

::: info Los scripts locales se ejecutan según su extensión: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
Usa `--` antes de los comandos en línea. `run` espera e imprime `output.log`.
:::

::: tip Los comandos en línea se guardan como `inline-command.sh` en el runner y se ejecutan con bash.
Si la espera automática falla, anota el Run ID impreso y usa `x gh anyrun wait -r <owner/repo> <run_id>`.
:::

::: tip
El runner es ubuntu-latest con bash, python3 y bun; instala cualquier otra cosa dentro de tu script.
:::


- **Ejemplos**:

Ejemplo: ejecutar una orden shell en línea

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Ejemplo: orden en línea con espacios entrecomillados (se conservan de principio a fin)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

Ejemplo: ejecutar una tubería en un runner Ubuntu limpio

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Ejemplo: subir y ejecutar un script shell local

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Ejemplo: ejecutar un script local de Python con python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Ejemplo: ejecutar un archivo local de TypeScript con bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Ejemplo: ejecutar un archivo JavaScript ESM local con bun

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

Escenario: usar el workflow de la rama dev (tras init en esa rama)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Uso**:

```sh
x gh anyrun run <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Orden en línea o ruta de un script local. Usa `--` para separar las opciones de la orden |


### x gh anyrun wait

Esperar a que finalice una ejecución del workflow



::: info Consulta el estado de la ejecución cada 10 segundos hasta que se complete, luego descarga `x-cmd-gh-anyrun-output`
e imprime `output.log`. `run` ya espera automáticamente; usa `wait` para una ejecución desacoplada.
:::


- **Ejemplos**:

Ejemplo: esperar una ejecución e imprimir la salida

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

Escenario: listar las ejecuciones de anyrun para encontrar un Run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Uso**:

```sh
x gh anyrun wait <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (lo imprime `x gh anyrun run`, u obténgalo con `x gh action run ll`) |

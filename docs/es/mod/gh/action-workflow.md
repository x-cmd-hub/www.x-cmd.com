---
url: /es/mod/gh/action-workflow.md
---
# x gh action workflow

Gestión de flujos de trabajo

## Ejemplos

Listar los flujos de trabajo de un repositorio

```sh
x gh action workflow ls --repo <owner/repo>
```

Listar el resumen de ejecuciones de un flujo de trabajo

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Ejecutar un flujo de trabajo creando un evento workflow_dispatch

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | Interfaz interactiva para mostrar información del flujo de trabajo |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | Listar los flujos de trabajo de un repositorio |
| [x gh action workflow view](#x-gh-action-workflow-view) | Listar el resumen de ejecuciones de un flujo de trabajo |
| [x gh action workflow run](#x-gh-action-workflow-run) | Ejecutar un flujo de trabajo creando un evento workflow_dispatch |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | Deshabilitar un flujo de trabajo |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | Habilitar un flujo de trabajo |


### x gh action workflow ls

Interfaz interactiva para mostrar información del flujo de trabajo


- **Uso**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

Listar los flujos de trabajo de un repositorio


- **Uso**:

```sh
x gh action workflow ll
```

### x gh action workflow view

Listar el resumen de ejecuciones de un flujo de trabajo


- **Uso**:

```sh
x gh action workflow view|v <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del flujo de trabajo (obtener con `x gh action workflow ls`) |


### x gh action workflow run

Ejecutar un flujo de trabajo creando un evento workflow_dispatch


- **Ejemplos**:

Ejecutar el flujo de trabajo &lt;workflow_name es Lint&gt; creando un evento workflow_dispatch

```sh
x gh action workflow run --repo <owner/repo> Lint
```

Ejecutar el evento workflow_dispatch del &lt;archivo remoto .github/workflows/lint.yml&gt; y usar parámetros de clave y valor

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

Ejecutar un evento workflow_dispatch y usar los parámetros de clave y valor desde la entrada estándar

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **Uso**:

```sh
x gh action workflow run|dispatch <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;name&gt; del flujo de trabajo o &lt;relative_file_path&gt; o .id=&lt;workflow_id&gt; |


### x gh action workflow disable

Deshabilitar un flujo de trabajo


- **Uso**:

```sh
x gh action workflow disable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del flujo de trabajo (obtener con `x gh action workflow ls`) |


### x gh action workflow enable

Habilitar un flujo de trabajo


- **Uso**:

```sh
x gh action workflow enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del flujo de trabajo (obtener con `x gh action workflow ls`) |

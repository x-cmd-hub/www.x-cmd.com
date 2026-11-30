---
url: /es/mod/gh/wf.md
---
# x gh wf

abreviatura de `x gh action workflow`

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | Interfaz interactiva para mostrar información del flujo de trabajo |
| [x gh wf ll](#x-gh-wf-ll) | Listar los flujos de trabajo de un repositorio |
| [x gh wf view](#x-gh-wf-view) | Listar el resumen de ejecuciones de un flujo de trabajo |
| [x gh wf run](#x-gh-wf-run) | Ejecutar un flujo de trabajo creando un evento workflow_dispatch |
| [x gh wf disable](#x-gh-wf-disable) | Deshabilitar un flujo de trabajo |
| [x gh wf enable](#x-gh-wf-enable) | Habilitar un flujo de trabajo |


### x gh wf ls

Interfaz interactiva para mostrar información del flujo de trabajo


- **Uso**:

```sh
x gh wf ls
```

### x gh wf ll

Listar los flujos de trabajo de un repositorio


- **Uso**:

```sh
x gh wf ll
```

### x gh wf view

Listar el resumen de ejecuciones de un flujo de trabajo


- **Uso**:

```sh
x gh wf view|v <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del flujo de trabajo (obtener con `x gh action workflow ls`) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;name&gt; del flujo de trabajo o &lt;relative_file_path&gt; o .id=&lt;workflow_id&gt; |


### x gh wf disable

Deshabilitar un flujo de trabajo


- **Uso**:

```sh
x gh wf disable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del flujo de trabajo (obtener con `x gh action workflow ls`) |


### x gh wf enable

Habilitar un flujo de trabajo


- **Uso**:

```sh
x gh wf enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del flujo de trabajo (obtener con `x gh action workflow ls`) |

---
url: /es/mod/gh/action.md
---
# x gh action

gestión de GitHub actions

## Ejemplos

Listar los flujos de trabajo de un repositorio

```sh
x gh action workflow ls --repo <owner/repo>
```

Listar el resumen de ejecuciones de un flujo de trabajo

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Listar las ejecuciones de flujos de trabajo en un repositorio

```sh
x gh action run ls --repo <owner/repo>
```

Descargar el artefacto &lt;artifact_id&gt; de los artefactos del repositorio &lt;owner/repo&gt; en la ruta local predeterminada

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh action workflow](/es/mod/gh/action-workflow.md) | Gestión de flujos de trabajo |
| [x gh action run](/es/mod/gh/action-run.md) | Gestión de ejecuciones |
| [x gh action artifact](/es/mod/gh/action-artifact.md) | Gestión de artefactos |

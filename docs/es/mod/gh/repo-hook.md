---
url: /es/mod/gh/repo-hook.md
---
# x gh repo hook

gestión de webhooks del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | Listar webhooks del repositorio |
| [x gh repo hook create](#x-gh-repo-hook-create) | Crear webhook del repositorio |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | Editar la configuración del webhook del repositorio |
| [x gh repo hook info](#x-gh-repo-hook-info) | Mostrar información detallada del webhook del repositorio |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | Eliminar webhook del repositorio |


### x gh repo hook ls

Listar webhooks del repositorio


- **Uso**:

```sh
x gh repo hook ls
```

### x gh repo hook create

Crear webhook del repositorio



::: tip
eventos: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Uso**:

```sh
x gh repo hook create
```

### x gh repo hook edit

Editar la configuración del webhook del repositorio



::: tip
eventos: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Uso**:

```sh
x gh repo hook edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del webhook (obtener con `x gh repo hook ls`) |


### x gh repo hook info

Mostrar información detallada del webhook del repositorio


- **Uso**:

```sh
x gh repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del webhook (obtener con `x gh repo hook ls`) |


### x gh repo hook rm

Eliminar webhook del repositorio


- **Uso**:

```sh
x gh repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del webhook (obtener con `x gh repo hook ls`) |

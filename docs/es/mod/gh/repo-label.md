---
url: /es/mod/gh/repo-label.md
---
# x gh repo label

gestión de etiquetas de incidencias del repositorio

## Ejemplos

Listar todas las etiquetas del repositorio x-cmd/x-cmd

```sh
x gh repo label ls -r x-cmd/x-cmd
```

Crear una etiqueta "enhancement" para x-cmd/x-cmd

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

Eliminar la etiqueta "enhancement" de x-cmd/x-cmd

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | Listar todas las etiquetas del repositorio |
| [x gh repo label create](#x-gh-repo-label-create) | Crear una etiqueta para el repositorio |
| [x gh repo label edit](#x-gh-repo-label-edit) | Actualizar una etiqueta del repositorio |
| [x gh repo label rm](#x-gh-repo-label-rm) | Eliminar una etiqueta del repositorio |


### x gh repo label ls

Listar todas las etiquetas del repositorio


- **Uso**:

```sh
x gh repo label ls
```

### x gh repo label create

Crear una etiqueta para el repositorio


- **Uso**:

```sh
x gh repo label create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta |


### x gh repo label edit

Actualizar una etiqueta del repositorio


- **Uso**:

```sh
x gh repo label edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta |


### x gh repo label rm

Eliminar una etiqueta del repositorio


- **Uso**:

```sh
x gh repo label rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta |

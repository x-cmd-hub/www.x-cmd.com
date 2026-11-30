---
url: /es/mod/gh/repo-topic.md
---
# x gh repo topic

gestión de temas del repositorio

## Ejemplos

Listar todos los temas del repositorio x-cmd/x-cmd

```sh
x gh repo topic add -r user/x-cmd bug
```

Añade un tema llamado bug al repositorio x-cmd

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | Listar todos los temas del repositorio |
| [x gh repo topic add](#x-gh-repo-topic-add) | Añadir temas al repositorio |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | Reemplazar todos los temas del repositorio |


### x gh repo topic ls

Listar todos los temas del repositorio


- **Uso**:

```sh
x gh repo topic ls
```

### x gh repo topic add

Añadir temas al repositorio


- **Uso**:

```sh
x gh repo topic add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Los temas a añadir al repositorio (separados por ,) |


### x gh repo topic replace

Reemplazar todos los temas del repositorio


- **Uso**:

```sh
x gh repo topic replace <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Los temas con los que se reemplazarán los del repositorio (separados por ,) |

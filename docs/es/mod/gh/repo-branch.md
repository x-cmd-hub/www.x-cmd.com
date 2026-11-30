---
url: /es/mod/gh/repo-branch.md
---
# x gh repo branch

gestión de ramas del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | Interfaz interactiva muestra las ramas del repositorio |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | Listar la lista de ramas del repositorio |
| [x gh repo branch info](#x-gh-repo-branch-info) | Mostrar los detalles de la rama |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | Mostrar la información de referencia de la rama |
| [x gh repo branch create](#x-gh-repo-branch-create) | Crear rama del repositorio |
| [x gh repo branch default](#x-gh-repo-branch-default) | Configurar la rama por defecto del repositorio |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | renombrar la rama del repositorio |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | Eliminar rama del repositorio |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | gestión de ramas de protección del repositorio |


### x gh repo branch ls

Interfaz interactiva muestra las ramas del repositorio


- **Ejemplos**:

Usando una interfaz interactiva, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

Usando una interfaz interactiva, listar todas las ramas protegidas del repositorio x-cmd/x-cmd

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

Listar la lista de ramas del repositorio


- **Ejemplos**:

Listar todas las ramas del repositorio x-cmd/x-cmd con tabla de terminal

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

Listar todas las ramas protegidas del repositorio x-cmd/x-cmd con tabla de terminal

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo branch ll
```

### x gh repo branch info

Mostrar los detalles de la rama


- **Ejemplos**:

Listar los detalles de la rama main en el repositorio x-cmd/x-cmd

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x gh repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch ref

Mostrar la información de referencia de la rama


- **Ejemplos**:

Mostrar la información de referencia de la rama main de x-cmd/x-cmd

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **Uso**:

```sh
x gh repo branch ref <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch create

Crear rama del repositorio


- **Uso**:

```sh
x gh repo branch create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch default

Configurar la rama por defecto del repositorio


- **Uso**:

```sh
x gh repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch rename

renombrar la rama del repositorio


- **Uso**:

```sh
x gh repo branch rename <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre nuevo de la rama |


### x gh repo branch rm

Eliminar rama del repositorio


- **Uso**:

```sh
x gh repo branch rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch protection

gestión de ramas de protección del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | lista de ramas de protección |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | información de la rama de protección |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | Configurar la rama de protección del repositorio |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | Eliminar la estrategia de rama de protección del repositorio |


### x gh repo branch protection ls

lista de ramas de protección


- **Uso**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

información de la rama de protección


- **Uso**:

```sh
x gh repo branch protection info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch protection set

Configurar la rama de protección del repositorio


- **Uso**:

```sh
x gh repo branch protection set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x gh repo branch protection unset

Eliminar la estrategia de rama de protección del repositorio


- **Uso**:

```sh
x gh repo branch protection unset <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |

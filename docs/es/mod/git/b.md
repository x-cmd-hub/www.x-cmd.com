---
url: /es/mod/git/b.md
---
# x git b

Gestor de ramas mejorado

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | Listar ramas |
| [x git b mv](#x-git-b-mv) | Renombrar rama |
| [x git b cp](#x-git-b-cp) | Copiar rama |
| [x git b rm](#x-git-b-rm) | Eliminar rama |
| [x git b desc](#x-git-b-desc) | Mostrar la descripción de la rama |
| [x git b map](#x-git-b-map) | Seleccionar una acción colectiva de rama |


### x git b ls

Listar ramas


- **Uso**:

```sh
x git b|branch ls
```

### x git b mv

Renombrar rama


- **Uso**:

```sh
x git b|branch mv <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama antiguo |
| `#2` | nombre de rama nuevo |


### x git b cp

Copiar rama


- **Uso**:

```sh
x git b|branch cp <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama base |
| `#2` | nombre de rama nuevo |


### x git b rm

Eliminar rama


- **Uso**:

```sh
x git b|branch rm <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | nombre de rama |


### x git b desc

Mostrar la descripción de la rama


- **Uso**:

```sh
x git b|branch desc <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` |  |


### x git b map

Seleccionar una acción colectiva de rama


- **Uso**:

```sh
x git b|branch map <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del remoto |
| `#2` | código de acción |

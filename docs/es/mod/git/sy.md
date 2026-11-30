---
url: /es/mod/git/sy.md
---
# x git sy

acción de sincronización de git

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | sincronizar el seguimiento y conectar la rama remota |
| [x git sy pull](#x-git-sy-pull) | extracción remota sincronizada |
| [x git sy push](#x-git-sy-push) | envío remoto sincronizado |
| [x git sy run](#x-git-sy-run) | sincronizar el repositorio remoto |


### x git sy track

sincronizar el seguimiento y conectar la rama remota


- **Uso**:

```sh
x git sy|sync track <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | rama local |
| `#2` | rama remota |


### x git sy pull

extracción remota sincronizada


- **Uso**:

```sh
x git sy|sync pull <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del remoto |


### x git sy push

envío remoto sincronizado


- **Uso**:

```sh
x git sy|sync push <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre o url del remoto |


### x git sy run

sincronizar el repositorio remoto


- **Uso**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | nombre o url del remoto |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--clean`, `-c` | guardar en el stash los cambios sin confirmar si los hay |

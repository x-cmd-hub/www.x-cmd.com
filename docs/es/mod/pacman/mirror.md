---
url: /es/mod/pacman/mirror.md
---
# x pacman mirror

Mostrar o cambiar el espejo actual usado por pacman

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | Listar las fuentes de espejo disponibles |
| [x pacman mirror current](#x-pacman-mirror-current) | Obtener la URL de la fuente de espejo actual |
| [x pacman mirror set](#x-pacman-mirror-set) | Establecer la fuente de espejo: seleccione una de las fuentes actuales y luego configúrela |
| [x pacman mirror unset](#x-pacman-mirror-unset) | Restaurar la configuración de espejo |


### x pacman mirror ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x pacman mirror ls
```

### x pacman mirror current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x pacman mirror current
```

### x pacman mirror set

Establecer la fuente de espejo: seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x pacman mirror set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x pacman mirror unset

Restaurar la configuración de espejo


- **Uso**:

```sh
x pacman mirror unset
```
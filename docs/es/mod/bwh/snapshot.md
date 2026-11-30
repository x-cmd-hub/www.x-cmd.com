---
url: /es/mod/bwh/snapshot.md
---
# x bwh snapshot

Gestione las instantáneas de su VPS.

## Ejemplos

Enumera todas las instantáneas disponibles para la VPS actual.

```sh
x bwh snapshot list
```

Crea una nueva instantánea con la descripción indicada.

```sh
x bwh snapshot create <description>
```

Elimina la instantánea especificada.

```sh
x bwh snapshot delete <fileName>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | Crear una instantánea. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | Obtener la lista de instantáneas. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | Eliminar la instantánea por nombre de archivo. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | Restaurar la instantánea por nombre de archivo. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | Establecer o quitar el atributo sticky. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | Desactiva la capacidad de establecer o quitar propiedades sticky |
| [x bwh snapshot export](#x-bwh-snapshot-export) | Genera un token con el que la instantánea se puede transferir a otra instancia. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | Importa una instantánea desde otra instancia identificada por VEID y Token. |


### x bwh snapshot create

Crear una instantánea.


- **Uso**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

Obtener la lista de instantáneas.


- **Uso**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

Eliminar la instantánea por nombre de archivo.


- **Uso**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

Restaurar la instantánea por nombre de archivo.


- **Uso**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

Establecer o quitar el atributo sticky.


- **Uso**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

Desactiva la capacidad de establecer o quitar propiedades sticky


- **Uso**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

Genera un token con el que la instantánea se puede transferir a otra instancia.


- **Uso**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

Importa una instantánea desde otra instancia identificada por VEID y Token.


- **Uso**:

```sh
x bwh snapshot import
```
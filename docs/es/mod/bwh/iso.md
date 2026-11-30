---
url: /es/mod/bwh/iso.md
---
# x bwh iso

Gestione las imágenes ISO de su VPS.

## Ejemplos

Ver y proporcionar la información de la imagen instalada.

```sh
x bwh iso
```

Ver la información de la imagen instalada actualmente

```sh
x bwh iso current
```

Establecer la imagen ISO de arranque en ubuntu-20.04-x86_64

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | Ver la información actual del espejo |
| [x bwh iso ls](#x-bwh-iso-ls) | Ver la lista de sistemas operativos disponibles |
| [x bwh iso unmount](#x-bwh-iso-unmount) | Elimina la imagen ISO y configura la VM para arrancar desde el almacenamiento principal. |
| [x bwh iso mount](#x-bwh-iso-mount) | Establece la imagen ISO desde la que arrancar. |


### x bwh iso current

Ver la información actual del espejo


- **Uso**:

```sh
x bwh iso current
```

### x bwh iso ls

Ver la lista de sistemas operativos disponibles


- **Uso**:

```sh
x bwh iso ls
```

### x bwh iso unmount

Elimina la imagen ISO y configura la VM para arrancar desde el almacenamiento principal.


- **Uso**:

```sh
x bwh iso unmount
```

### x bwh iso mount

Establece la imagen ISO desde la que arrancar.


- **Uso**:

```sh
x bwh iso mount
```
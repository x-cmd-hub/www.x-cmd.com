---
url: /es/mod/mac/disk.md
---
# x mac disk

Gestión de discos

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | Mostrar la lista de discos |
| [x mac disk info](#x-mac-disk-info) | Consultar la información del disco |
| [x mac disk eject](#x-mac-disk-eject) | Expulsar todos los discos que se puedan expulsar |
| [x mac disk fs](#x-mac-disk-fs) | Enumerar los tipos de sistemas de archivos compatibles con el sistema operativo MacOS |


### x mac disk list

Mostrar la lista de discos


- **Uso**:

```sh
x mac disk list|ls
```

### x mac disk info

Consultar la información del disco


- **Uso**:

```sh
x mac disk info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Identificador de disco, como /dev/disk0. |


### x mac disk eject

Expulsar todos los discos que se puedan expulsar


- **Uso**:

```sh
x mac disk eject
```

### x mac disk fs

Enumerar los tipos de sistemas de archivos compatibles con el sistema operativo MacOS


- **Uso**:

```sh
x mac disk fs
```
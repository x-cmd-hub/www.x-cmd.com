---
url: /pt-pt/mod/mac/disk.md
---
# x mac disk

Gestão de discos

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | Mostrar a lista de discos |
| [x mac disk info](#x-mac-disk-info) | Verificar as informações do disco |
| [x mac disk eject](#x-mac-disk-eject) | Ejetar todos os discos que podem ser ejetados |
| [x mac disk fs](#x-mac-disk-fs) | Listar os tipos de sistemas de ficheiros suportados pelo sistema operativo MacOS |


### x mac disk list

Mostrar a lista de discos


- **Utilização**:

```sh
x mac disk list|ls
```

### x mac disk info

Verificar as informações do disco


- **Utilização**:

```sh
x mac disk info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Identificador do disco, como /dev/disk0. |


### x mac disk eject

Ejetar todos os discos que podem ser ejetados


- **Utilização**:

```sh
x mac disk eject
```

### x mac disk fs

Listar os tipos de sistemas de ficheiros suportados pelo sistema operativo MacOS


- **Utilização**:

```sh
x mac disk fs
```
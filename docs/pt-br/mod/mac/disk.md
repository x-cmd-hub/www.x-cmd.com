---
url: /pt-br/mod/mac/disk.md
---
# x mac disk

Gerenciamento de discos

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | Mostrar a lista de discos |
| [x mac disk info](#x-mac-disk-info) | Verificar as informações do disco |
| [x mac disk eject](#x-mac-disk-eject) | Ejetar todos os discos que podem ser ejetados |
| [x mac disk fs](#x-mac-disk-fs) | Listar os tipos de sistemas de arquivos suportados pelo sistema operacional MacOS |


### x mac disk list

Mostrar a lista de discos


- **Uso**:

```sh
x mac disk list|ls
```

### x mac disk info

Verificar as informações do disco


- **Uso**:

```sh
x mac disk info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Identificador do disco, como /dev/disk0. |


### x mac disk eject

Ejetar todos os discos que podem ser ejetados


- **Uso**:

```sh
x mac disk eject
```

### x mac disk fs

Listar os tipos de sistemas de arquivos suportados pelo sistema operacional MacOS


- **Uso**:

```sh
x mac disk fs
```
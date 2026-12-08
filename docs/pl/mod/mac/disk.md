---
url: /pl/mod/mac/disk.md
---
# x mac disk

Zarządzanie dyskami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | Pokaż listę dysków |
| [x mac disk info](#x-mac-disk-info) | Sprawdź informacje o dysku |
| [x mac disk eject](#x-mac-disk-eject) | Wyrzuć wszystkie dyski, które można wysunąć |
| [x mac disk fs](#x-mac-disk-fs) | Wypisz typy systemów plików obsługiwanych przez system operacyjny MacOS |


### x mac disk list

Pokaż listę dysków


- **Użycie**:

```sh
x mac disk list|ls
```

### x mac disk info

Sprawdź informacje o dysku


- **Użycie**:

```sh
x mac disk info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator dysku, na przykład /dev/disk0. |


### x mac disk eject

Wyrzuć wszystkie dyski, które można wysunąć


- **Użycie**:

```sh
x mac disk eject
```

### x mac disk fs

Wypisz typy systemów plików obsługiwanych przez system operacyjny MacOS


- **Użycie**:

```sh
x mac disk fs
```
---
url: /pl/mod/git/b.md
---
# x git b

Ulepszony menedżer gałęzi

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | Wypisz gałęzie |
| [x git b mv](#x-git-b-mv) | Zmień nazwę gałęzi |
| [x git b cp](#x-git-b-cp) | Kopiuj gałąź |
| [x git b rm](#x-git-b-rm) | Usuń gałąź |
| [x git b desc](#x-git-b-desc) | Pokaż opis gałęzi |
| [x git b map](#x-git-b-map) | Wybierz zbiorczą operację na gałęziach |


### x git b ls

Wypisz gałęzie


- **Użycie**:

```sh
x git b|branch ls
```

### x git b mv

Zmień nazwę gałęzi


- **Użycie**:

```sh
x git b|branch mv <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | stara nazwa gałęzi |
| `#2` | nowa nazwa gałęzi |


### x git b cp

Kopiuj gałąź


- **Użycie**:

```sh
x git b|branch cp <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi bazowej |
| `#2` | nowa nazwa gałęzi |


### x git b rm

Usuń gałąź


- **Użycie**:

```sh
x git b|branch rm <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | nazwa gałęzi |


### x git b desc

Pokaż opis gałęzi


- **Użycie**:

```sh
x git b|branch desc <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` |  |


### x git b map

Wybierz zbiorczą operację na gałęziach


- **Użycie**:

```sh
x git b|branch map <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa zdalnego repozytorium |
| `#2` | kod operacji |

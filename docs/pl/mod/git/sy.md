---
url: /pl/mod/git/sy.md
---
# x git sy

operacja synchronizacji git

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | zsynchronizuj śledzenie i połącz zdalną gałąź |
| [x git sy pull](#x-git-sy-pull) | zsynchronizowany pull ze zdalnego |
| [x git sy push](#x-git-sy-push) | zsynchronizowany push do zdalnego |
| [x git sy run](#x-git-sy-run) | zsynchronizuj zdalne repozytorium |


### x git sy track

zsynchronizuj śledzenie i połącz zdalną gałąź


- **Użycie**:

```sh
x git sy|sync track <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | gałąź lokalna |
| `#2` | gałąź zdalna |


### x git sy pull

zsynchronizowany pull ze zdalnego


- **Użycie**:

```sh
x git sy|sync pull <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa zdalnego repozytorium |


### x git sy push

zsynchronizowany push do zdalnego


- **Użycie**:

```sh
x git sy|sync push <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa lub URL zdalnego repozytorium |


### x git sy run

zsynchronizuj zdalne repozytorium


- **Użycie**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | nazwa lub URL zdalnego repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--clean`, `-c` | schowaj niezatwierdzone zmiany w stashu, jeśli są |

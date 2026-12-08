---
url: /pl/mod/gh/repo-label.md
---
# x gh repo label

zarządzanie etykietami issue repozytorium

## Przykłady

Wypisz wszystkie etykiety repozytorium x-cmd/x-cmd

```sh
x gh repo label ls -r x-cmd/x-cmd
```

Utwórz etykietę "enhancement" dla x-cmd/x-cmd

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

Usuń etykietę "enhancement" z x-cmd/x-cmd

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | wypisz wszystkie etykiety repozytorium |
| [x gh repo label create](#x-gh-repo-label-create) | utwórz etykietę dla repozytorium |
| [x gh repo label edit](#x-gh-repo-label-edit) | Zaktualizuj etykietę repozytorium |
| [x gh repo label rm](#x-gh-repo-label-rm) | Usuń etykietę repozytorium |


### x gh repo label ls

wypisz wszystkie etykiety repozytorium


- **Użycie**:

```sh
x gh repo label ls
```

### x gh repo label create

utwórz etykietę dla repozytorium


- **Użycie**:

```sh
x gh repo label create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa etykiety |


### x gh repo label edit

Zaktualizuj etykietę repozytorium


- **Użycie**:

```sh
x gh repo label edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa etykiety |


### x gh repo label rm

Usuń etykietę repozytorium


- **Użycie**:

```sh
x gh repo label rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa etykiety |

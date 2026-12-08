---
url: /pl/mod/eget/cache.md
---
# x eget cache

Zunifikowane zarządzanie pamięciami podręcznymi eget (archiwa surowe + rozpakowane binaria snap)


::: tip eget trzyma dwie pamięci podręczne:
- `cache/<owner>--<repo>/<version>/<asset>` — surowo pobrane archiwum, zweryfikowane przez SHA-256.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — rozpakowany plik binarny gotowy do uruchomienia.

`snap` / `use` / `upgrade` współdzielą pamięć snap; `download` domyślnie korzysta z pamięci archiwów.
:::

::: tip `clear` stosuje inne reguły: archiwum zachowuje N wersji na repozytorium (domyślnie 5); snap zachowuje tylko `.default-version` (aktywny plik binarny).
Domyślna wersja snap jest chroniona przed `clear` — aby ją usunąć, użyj `rm <owner/repo>` lub `purge`.
:::


## Przykłady

Wypisz wszystkie wpisy pamięci podręcznej (kolumny KIND / REPO / VERSION / BYTES)

```sh
x eget cache ls
```

Pokaż ścieżkę i rozmiar trzech pamięci podręcznych (archive / snap / use list)

```sh
x eget cache info
```

Wyczyść: archive zachowuje 5 wersji na repozytorium; snap zachowuje tylko .default-version

```sh
x eget cache clear 5
```

Usuń pamięć archive + snap repozytorium

```sh
x eget cache rm jqlang/jq
```

Usuń według URL (równoważne owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

Wyczyść wszystko (nieodwracalne)

```sh
x eget cache purge
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | Wypisz wpisy pamięci archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | Pokaż ścieżkę i rozmiar trzech pamięci podręcznych |
| [x eget cache clear](#x-eget-cache-clear) | Przytnij stare wersje (archive zachowuje N na repozytorium, domyślnie 5; snap zachowuje .default-version) |
| [x eget cache purge](#x-eget-cache-purge) | Wyczyść obie pamięci podręczne (nieodwracalne) |
| [x eget cache rm](#x-eget-cache-rm) | Usuń pojedyncze repozytorium z obu pamięci podręcznych |


### x eget cache ls

Wypisz wpisy pamięci archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **Przykłady**:

Wypisz wszystkie wpisy pamięci podręcznej

```sh
x eget cache ls
```

Pokaż pierwsze wpisy

```sh
x eget cache ls | head
```

- **Użycie**:

```sh
x eget cache ls
```

### x eget cache info

Pokaż ścieżkę i rozmiar trzech pamięci podręcznych


- **Przykłady**:

Pokaż ścieżkę i rozmiar archive / snap / use list

```sh
x eget cache info
```

- **Użycie**:

```sh
x eget cache info
```

### x eget cache clear

Przytnij stare wersje (archive zachowuje N na repozytorium, domyślnie 5; snap zachowuje .default-version)


- **Przykłady**:

Wyczyść: archive zachowuje 5 wersji na repozytorium; snap zachowuje tylko .default-version

```sh
x eget cache clear 5
```

Usuń wszystkie archiwa, snap zachowuje tylko .default-version

```sh
x eget cache clear 0
```

- **Użycie**:

```sh
x eget cache clear
```

### x eget cache purge

Wyczyść obie pamięci podręczne (nieodwracalne)


- **Przykłady**:

Wyczyść wszystko (nieodwracalne; kolejne use/snap pobierze ponownie)

```sh
x eget cache purge
```

- **Użycie**:

```sh
x eget cache purge
```

### x eget cache rm

Usuń pojedyncze repozytorium z obu pamięci podręcznych


- **Przykłady**:

Usuń według owner/repo

```sh
x eget cache rm jqlang/jq
```

Usuń według URL (równoważne owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **Użycie**:

```sh
x eget cache rm
```
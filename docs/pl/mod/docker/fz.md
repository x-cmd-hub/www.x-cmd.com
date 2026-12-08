---
url: /pl/mod/docker/fz.md
---
# x docker fz

Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów


::: tip
- ctrl-w: Przełącz zawijanie wierszy w podglądzie
- ctrl-r: Zmień rozmiar podglądu lub go ukryj
- ctrl-s/tab: Przełącz widok (obrazy/kontenery)
- enter: Otwórz menu akcji
:::


## Przykłady

Otwórz interaktywny interfejs, aby przeglądać i zarządzać uruchomionymi kontenerami

```sh
x docker fz
```

Otwórz interaktywny interfejs, aby wyświetlić obrazy lokalne i wykonać akcje, takie jak usunięcie lub uruchomienie

```sh
x docker fz img
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie |
| [x docker fz ps](#x-docker-fz-ps) | Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect |


### x docker fz img

Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie


- **Użycie**:

```sh
x docker fz img
```

### x docker fz ps

Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect


- **Użycie**:

```sh
x docker fz ps
```
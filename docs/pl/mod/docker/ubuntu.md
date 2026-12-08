---
url: /pl/mod/docker/ubuntu.md
---
# x docker ubuntu

Piaskownica aplikacji oparta na Ubuntu


::: tip
Ta funkcja jest w fazie eksperymentalnych testów. Może być niestabilna i w przyszłych wersjach ulegać znaczącym zmianom.
:::


## Przykłady

Uruchom typeinc, aby przetestować szybkość i dokładność pisania

```sh
xd ubu typeinc
```

Użyj oficjalnego narzędzia gemini-cli firmy Google do interakcji z modelem Gemini w wierszu poleceń

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Wyszukaj informacje o ASN i routingu dla bing.com

```sh
xd ubu asn -n bing.com
```

Przeanalizuj status rejestracji i dostępność wielu domen

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

Uruchom firework, aby podziwiać piękne fajerwerki w terminalu (używa cargo w kontenerze do pobrania i zbudowania z projektu firework-rs)

```sh
xd ubu cargo/firework-rs:firework
```

Przekaż informacje o znakach ASCII w formacie YAML do yq w celu przetworzenia

```sh
x ascii --yml | xd ubu yq
```

## Użycie

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia oprogramowania |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | Zarządzaj obrazami utworzonymi przez "x docker ubuntu" (obrazy z prefiksem xub-) |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | Wyświetl kontenery utworzone przez "x docker ubuntu" (z prefiksem xub-) |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany |


### x docker ubuntu image

Zarządzaj obrazami utworzonymi przez "x docker ubuntu" (obrazy z prefiksem xub-)


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | Lista obrazów |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | Sprawdź, czy wskazany obraz Docker istnieje |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | Pobierz identyfikator wskazanego obrazu Docker |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | Wypisz identyfikatory wszystkich lokalnych obrazów Docker |


### x docker ubuntu image ls

Lista obrazów


- **Użycie**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

Sprawdź, czy wskazany obraz Docker istnieje


- **Przykłady**:

Sprawdź, czy obraz "alpine:latest" istnieje

```sh
x docker image exist alpine:latest
```

- **Użycie**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker ubuntu image id

Pobierz identyfikator wskazanego obrazu Docker


- **Przykłady**:

Pobierz identyfikator obrazu alpine:latest

```sh
x docker image id alpine:latest
```

- **Użycie**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker ubuntu image lsid

Wypisz identyfikatory wszystkich lokalnych obrazów Docker


- **Użycie**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

Wyświetl kontenery utworzone przez "x docker ubuntu" (z prefiksem xub-)


- **Użycie**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów



::: tip
- ctrl-w: Przełącz zawijanie wierszy w podglądzie
- ctrl-r: Zmień rozmiar podglądu lub go ukryj
- ctrl-s/tab: Przełącz widok (obrazy/kontenery)
- enter: Otwórz menu akcji
:::


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect |


### x docker ubuntu fz img

Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie


- **Użycie**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect


- **Użycie**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany


- **Użycie**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia programu |

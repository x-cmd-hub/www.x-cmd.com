---
url: /pl/mod/docker/debian.md
---
# x docker debian

Piaskownica aplikacji oparta na Debian


::: tip
Ta funkcja jest w fazie eksperymentalnych testów. Może być niestabilna i w przyszłych wersjach ulegać znaczącym zmianom.
:::


## Przykłady

Uruchom typeinc, aby przetestować szybkość i dokładność pisania

```sh
xd deb typeinc
```

Użyj oficjalnego narzędzia gemini-cli firmy Google do interakcji z modelem Gemini w wierszu poleceń

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Wyszukaj informacje o ASN i routingu dla bing.com

```sh
xd deb asn -n bing.com
```

Przeanalizuj status rejestracji i dostępność wielu domen

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

Uruchom firework, aby podziwiać piękne fajerwerki w terminalu (używa cargo w kontenerze do pobrania i zbudowania z projektu firework-rs)

```sh
xd deb cargo/firework-rs:firework
```

Przekaż informacje o znakach ASCII w formacie YAML do yq w celu przetworzenia

```sh
x ascii --yml | xd deb yq
```

## Użycie

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia oprogramowania |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | Zarządzaj obrazami utworzonymi przez "x docker debian" (obrazy z prefiksem xde-) |
| [x docker debian ps](#x-docker-debian-ps) | Wyświetl kontenery utworzone przez "x docker debian" (z prefiksem xde-) |
| [x docker debian fz](#x-docker-debian-fz) | Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów |
| [x docker debian snap](#x-docker-debian-snap) | Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany |


### x docker debian image

Zarządzaj obrazami utworzonymi przez "x docker debian" (obrazy z prefiksem xde-)


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | Lista obrazów |
| [x docker debian image exist](#x-docker-debian-image-exist) | Sprawdź, czy wskazany obraz Docker istnieje |
| [x docker debian image id](#x-docker-debian-image-id) | Pobierz identyfikator wskazanego obrazu Docker |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | Wypisz identyfikatory wszystkich lokalnych obrazów Docker |


### x docker debian image ls

Lista obrazów


- **Użycie**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

Sprawdź, czy wskazany obraz Docker istnieje


- **Przykłady**:

Sprawdź, czy obraz "alpine:latest" istnieje

```sh
x docker image exist alpine:latest
```

- **Użycie**:

```sh
x docker debian|deb image|img exist <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker debian image id

Pobierz identyfikator wskazanego obrazu Docker


- **Przykłady**:

Pobierz identyfikator obrazu alpine:latest

```sh
x docker image id alpine:latest
```

- **Użycie**:

```sh
x docker debian|deb image|img id <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker debian image lsid

Wypisz identyfikatory wszystkich lokalnych obrazów Docker


- **Użycie**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

Wyświetl kontenery utworzone przez "x docker debian" (z prefiksem xde-)


- **Użycie**:

```sh
x docker debian|deb ps
```

### x docker debian fz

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
| [x docker debian fz img](#x-docker-debian-fz-img) | Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect |


### x docker debian fz img

Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie


- **Użycie**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect


- **Użycie**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany


- **Użycie**:

```sh
x docker debian|deb snap <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia programu |

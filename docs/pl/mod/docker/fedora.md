---
url: /pl/mod/docker/fedora.md
---
# x docker fedora

Piaskownica aplikacji oparta na Fedora


::: tip
Ta funkcja jest w fazie eksperymentalnych testów. Może być niestabilna i w przyszłych wersjach ulegać znaczącym zmianom.
:::


## Przykłady

Uruchom typeinc, aby przetestować szybkość i dokładność pisania

```sh
xd fed typeinc
```

Użyj oficjalnego narzędzia gemini-cli firmy Google do interakcji z modelem Gemini w wierszu poleceń

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Wyszukaj informacje o ASN i routingu dla bing.com

```sh
xd fed asn -n bing.com
```

Przeanalizuj status rejestracji i dostępność wielu domen

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

Uruchom firework, aby podziwiać piękne fajerwerki w terminalu (używa cargo w kontenerze do pobrania i zbudowania z projektu firework-rs)

```sh
xd fed cargo/firework-rs:firework
```

Przekaż informacje o znakach ASCII w formacie YAML do yq w celu przetworzenia

```sh
x ascii --yml | xd fed yq
```

## Użycie

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia oprogramowania |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | Zarządzaj obrazami utworzonymi przez "x docker fedora" (obrazy z prefiksem xfe-) |
| [x docker fedora ps](#x-docker-fedora-ps) | Wyświetl kontenery utworzone przez "x docker fedora" (z prefiksem xfe-) |
| [x docker fedora fz](#x-docker-fedora-fz) | Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów |
| [x docker fedora snap](#x-docker-fedora-snap) | Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany |


### x docker fedora image

Zarządzaj obrazami utworzonymi przez "x docker fedora" (obrazy z prefiksem xfe-)


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | Lista obrazów |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | Sprawdź, czy wskazany obraz Docker istnieje |
| [x docker fedora image id](#x-docker-fedora-image-id) | Pobierz identyfikator wskazanego obrazu Docker |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | Wypisz identyfikatory wszystkich lokalnych obrazów Docker |


### x docker fedora image ls

Lista obrazów


- **Użycie**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

Sprawdź, czy wskazany obraz Docker istnieje


- **Przykłady**:

Sprawdź, czy obraz "alpine:latest" istnieje

```sh
x docker image exist alpine:latest
```

- **Użycie**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker fedora image id

Pobierz identyfikator wskazanego obrazu Docker


- **Przykłady**:

Pobierz identyfikator obrazu alpine:latest

```sh
x docker image id alpine:latest
```

- **Użycie**:

```sh
x docker fedora|fed image|img id <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker fedora image lsid

Wypisz identyfikatory wszystkich lokalnych obrazów Docker


- **Użycie**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

Wyświetl kontenery utworzone przez "x docker fedora" (z prefiksem xfe-)


- **Użycie**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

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
| [x docker fedora fz img](#x-docker-fedora-fz-img) | Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect |


### x docker fedora fz img

Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie


- **Użycie**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect


- **Użycie**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany


- **Użycie**:

```sh
x docker fedora|fed snap <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia programu |

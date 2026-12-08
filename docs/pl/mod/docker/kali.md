---
url: /pl/mod/docker/kali.md
---
# x docker kali

Piaskownica aplikacji oparta na Kali


::: tip
Ta funkcja jest w fazie eksperymentalnych testów. Może być niestabilna i w przyszłych wersjach ulegać znaczącym zmianom.
:::


## Przykłady

Uruchom typeinc, aby przetestować szybkość i dokładność pisania

```sh
xd kal typeinc
```

Użyj oficjalnego narzędzia gemini-cli firmy Google do interakcji z modelem Gemini w wierszu poleceń

```sh
xd kal --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Wyszukaj informacje o ASN i routingu dla bing.com

```sh
xd kal asn -n bing.com
```

Przeanalizuj status rejestracji i dostępność wielu domen

```sh
xd kal tldx x-cmd.com github.com xcmd-test.com
```

Uruchom firework, aby podziwiać piękne fajerwerki w terminalu (używa cargo w kontenerze do pobrania i zbudowania z projektu firework-rs)

```sh
xd kal cargo/firework-rs:firework
```

Przekaż informacje o znakach ASCII w formacie YAML do yq w celu przetworzenia

```sh
x ascii --yml | xd kal yq
```

## Użycie

```sh
x docker kali|kal [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia oprogramowania |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker kali image](#x-docker-kali-image) | Zarządzaj obrazami utworzonymi przez "x docker kali" (obrazy z prefiksem xka-) |
| [x docker kali ps](#x-docker-kali-ps) | Wyświetl kontenery utworzone przez "x docker kali" (z prefiksem xka-) |
| [x docker kali fz](#x-docker-kali-fz) | Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów |
| [x docker kali snap](#x-docker-kali-snap) | Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany |


### x docker kali image

Zarządzaj obrazami utworzonymi przez "x docker kali" (obrazy z prefiksem xka-)


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker kali image ls](#x-docker-kali-image-ls) | Lista obrazów |
| [x docker kali image exist](#x-docker-kali-image-exist) | Sprawdź, czy wskazany obraz Docker istnieje |
| [x docker kali image id](#x-docker-kali-image-id) | Pobierz identyfikator wskazanego obrazu Docker |
| [x docker kali image lsid](#x-docker-kali-image-lsid) | Wypisz identyfikatory wszystkich lokalnych obrazów Docker |


### x docker kali image ls

Lista obrazów


- **Użycie**:

```sh
x docker kali|kal image|img ls
```

### x docker kali image exist

Sprawdź, czy wskazany obraz Docker istnieje


- **Przykłady**:

Sprawdź, czy obraz "alpine:latest" istnieje

```sh
x docker image exist alpine:latest
```

- **Użycie**:

```sh
x docker kali|kal image|img exist <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker kali image id

Pobierz identyfikator wskazanego obrazu Docker


- **Przykłady**:

Pobierz identyfikator obrazu alpine:latest

```sh
x docker image id alpine:latest
```

- **Użycie**:

```sh
x docker kali|kal image|img id <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker kali image lsid

Wypisz identyfikatory wszystkich lokalnych obrazów Docker


- **Użycie**:

```sh
x docker kali|kal image|img lsid
```

### x docker kali ps

Wyświetl kontenery utworzone przez "x docker kali" (z prefiksem xka-)


- **Użycie**:

```sh
x docker kali|kal ps
```

### x docker kali fz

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
| [x docker kali fz img](#x-docker-kali-fz-img) | Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie |
| [x docker kali fz ps](#x-docker-kali-fz-ps) | Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect |


### x docker kali fz img

Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie


- **Użycie**:

```sh
x docker kali|kal fz img
```

### x docker kali fz ps

Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect


- **Użycie**:

```sh
x docker kali|kal fz ps
```

### x docker kali snap

Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany


- **Użycie**:

```sh
x docker kali|kal snap <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia programu |

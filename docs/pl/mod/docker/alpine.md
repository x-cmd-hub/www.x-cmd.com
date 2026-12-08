---
url: /pl/mod/docker/alpine.md
---
# x docker alpine

Piaskownica aplikacji oparta na Alpine


::: info Główne cele:
- Szybkie uruchamianie aplikacji: Szybko uruchamiać niemal 30 000 aplikacji dostępnych w menedżerze pakietów Alpine apk, a także ogromną liczbę aplikacji z ekosystemów takich jak Go, Rust, Node/Deno/Bun i pip. Pierwsze uruchomienie buduje lokalny obraz na żądanie, a kolejne korzystają z pamięci podręcznej, co zwiększa wydajność.
- Sandbox aplikacji: Zapewnić izolowane środowisko uruchomieniowe, które gwarantuje bezpieczeństwo aplikacji i zapobiega wpływowi na system hosta.



Plany na przyszłość:
- Dostosowanie do środowisk uruchomieniowych kontenerów, takich jak Podman
- Odpowiednia integracja narzędzi takich jak x-cmd, pixi, adsf i pkgx w celu rozszerzenia funkcjonalności
:::

::: tip
Ta funkcja jest w fazie eksperymentalnych testów. Może być niestabilna i w przyszłych wydaniach może ulec istotnym zmianom.
:::


## Przykłady

Uruchom typeinc, aby sprawdzić szybkość i dokładność pisania

```sh
xd alp typeinc
```

Użyj oficjalnego narzędzia gemini-cli firmy Google do interakcji z modelem Gemini z wiersza poleceń

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Sprawdź informacje o ASN i routingu dla bing.com

```sh
xd alp asn -n bing.com
```

Przeanalizuj status rejestracji i dostępność wielu domen

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

Uruchom firework, aby cieszyć się pięknymi fajerwerkami w terminalu (używa cargo w kontenerze do pobrania i zbudowania z projektu firework-rs)

```sh
xd alp cargo/firework-rs:firework
```

Przekaż informacje o znakach ASCII w formacie YAML do yq do przetworzenia

```sh
x ascii --yml | xd alp yq
```

## Użycie

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia programu |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | Zarządzanie obrazami utworzonymi przez "x docker alpine" (obrazy z prefiksem xal-) |
| [x docker alpine ps](#x-docker-alpine-ps) | Wyświetl kontenery utworzone przez "x docker alpine" (z prefiksem xal-) |
| [x docker alpine fz](#x-docker-alpine-fz) | Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów |
| [x docker alpine snap](#x-docker-alpine-snap) | Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany |


### x docker alpine image

Zarządzanie obrazami utworzonymi przez "x docker alpine" (obrazy z prefiksem xal-)


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | Lista obrazów |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | Sprawdź, czy wskazany obraz Docker istnieje |
| [x docker alpine image id](#x-docker-alpine-image-id) | Pobierz identyfikator wskazanego obrazu Docker |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | Wypisz identyfikatory wszystkich lokalnych obrazów Docker |


### x docker alpine image ls

Lista obrazów


- **Użycie**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

Sprawdź, czy wskazany obraz Docker istnieje


- **Przykłady**:

Sprawdź, czy obraz "alpine:latest" istnieje

```sh
x docker image exist alpine:latest
```

- **Użycie**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker alpine image id

Pobierz identyfikator wskazanego obrazu Docker


- **Przykłady**:

Pobierz identyfikator obrazu alpine:latest

```sh
x docker image id alpine:latest
```

- **Użycie**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker alpine image lsid

Wypisz identyfikatory wszystkich lokalnych obrazów Docker


- **Użycie**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

Wyświetl kontenery utworzone przez "x docker alpine" (z prefiksem xal-)


- **Użycie**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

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
| [x docker alpine fz img](#x-docker-alpine-fz-img) | Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect |


### x docker alpine fz img

Interaktywnie przeglądaj i wybieraj lokalne obrazy Dockera do działań takich jak uruchomienie lub usunięcie


- **Użycie**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

Interaktywnie wyświetla uruchomione kontenery i wykonuje typowe akcje, takie jak exec, stop czy inspect


- **Użycie**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany


- **Użycie**:

```sh
x docker alpine|alp snap <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Dostępne polecenia programu |

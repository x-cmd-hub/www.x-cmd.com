---
url: /pl/mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

Uruchom BISCORING (dwukierunkowe scoring międzyplatformowe) — liczy tylko zasoby zaprojektowane dla platformy docelowej i odrzuca fallbacki z twardym konfliktem


::: tip Ten sam kształt co `detect-test`, ale używa BISCORING: każdy zasób jest oceniany względem wszystkich 6 platform; kandydat dla platformy docelowej liczy się tylko wtedy, gdy jego wynik na tej platformie równa się maksimum międzyplatformowemu (zasób został zaprojektowany DLA tej platformy).
W przypadkach, gdy upstream nie wydał binarki (np. h5i na darwin/amd64), scoring jednej platformy ujawnia wariant zapasowy z wynikiem 5 i twardym konfliktem; scoring2 słusznie kończy się błędem, ukazując lukę po stronie upstreamu.

Domyślnym algorytmem dla `x eget download` / `resolve` pozostaje scoring; aby przełączyć, ustaw `___X_CMD_EGET_DETECT_MODE=scoring2`.
:::


## Przykłady

Pokaż wynik BISCORING dla h5i (na Intel Mac powinno się nie powieść)

```sh
x eget detect-scoring2 h5i-dev/h5i
```

BISCORING na darwin/arm64 (powinno wybrać aarch64-apple-darwin)

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## Użycie

```sh
x eget detect-scoring2 [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Platforma docelowa (domyślnie bieżący system) |
| `-t`, `--tag` |  | Określ tag wersji wydania |

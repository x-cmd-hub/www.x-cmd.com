---
url: /pl/mod/eget/lsasset.md
---
# x eget lsasset

Wypisuje assety wydania jako jednolity JSON (bez potoku wyboru assetów)


::: tip Dzieli ścieżkę pobierania danych z `x eget download` (awaria API → HTML), ale pomija dopasowywanie manifestu i ocenę assetów — zwraca surowy JSON wydania.
Użyj go do potokowego przekazywania danych do `jq` / narzędzi x-cmd, do debugowania tego, co eget naprawdę widzi, albo aby wyższy poziom skryptu wykonał własne filtrowanie.

Różni się od `x eget html`: `html` pomija API i tylko scrapinguje HTML (diagnostyka), a `lsasset` najpierw próbuje API, a potem sięga po HTML — lepsze do codziennego użycia.

Kształt wyjścia jest stały: `{tag_name, assets:[{name, browser_download_url, size, digest}]}` niezależnie od źródła (API lub HTML).
:::


## Przykłady

Wypisz wszystkie assety najnowszego wydania

```sh
x eget lsasset BurntSushi/ripgrep
```

Wypisz assety dla konkretnego znacznika

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

Przekieruj do jq, aby wyodrębnić nazwy plików

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## Użycie

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Określ znacznik wersji wydania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--pre-release` | Zezwól na wersje wstępne (tylko gdy nie podano --tag) |

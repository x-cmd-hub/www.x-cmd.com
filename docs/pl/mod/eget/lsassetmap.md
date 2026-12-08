---
url: /pl/mod/eget/lsassetmap.md
---
# x eget lsassetmap

Wypisuje najlepszego kandydata dla każdej platformy jako TSV (niezależna diagnostyka — nie zmienia wyboru pobierania)


::: tip Ten sam JSON wydania co `x eget lsasset`, ale wypisuje tylko 6 wierszy (darwin/linux/win × arm64/amd64), po jednym na platformę — co „eget wybrałby na tej platformie”. Puste sloty oznaczają, że żaden asset danej platformy nie przekroczył progu punktacji.
Różni się od `lsasset`: lsasset wypisuje każdy surowy asset; lsassetmap wypisuje najlepszy dla każdej platformy. Wybór assetów w `resolve` / `download` / `use` / `snap` pozostaje nienaruszony — to diagnostyka tylko do odczytu.

Przypadek użycia: gdy najlepszy wynik bieżącej platformy jest podejrzanie niski (ledwo przekracza 5), sprawdź, czy pozostałe nie mają znacznie wyższych wyników — to sygnał błędnego `--system` lub luki po stronie autora.
:::


## Przykłady

Zobacz najlepszy asset ripgrep w 6 platformach

```sh
x eget lsassetmap BurntSushi/ripgrep
```

Sprawdź, dla których platform h5i nie ma assetu

```sh
x eget lsassetmap h5i-dev/h5i
```

Mapa 6 platform dla konkretnego znacznika

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## Użycie

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Określ znacznik wersji wydania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--pre-release` | Zezwól na wersje wstępne (tylko gdy nie podano --tag) |

---
url: /pl/mod/eget/assetfit.md
---
# x eget assetfit

Widok dla każdego assetu — oznacza każdy asset etykietą fit


::: tip Jeden wiersz na każdy asset, z pojedynczą etykietą fit (nie etykiety łączone znakiem `+`).
Trzy postacie etykiet:
  - `platform/<os>/<arch>` — pojedyncza platforma (np. `platform/darwin/arm64`)
  - `platform/<os>/universal` — prawdziwy binarny fat/universal (nazwa zawiera token `universal` albo oba tokeny architektury)
  - `runtime/<type>` lub `runtime/<type>/<arch>` — format pakietu/interpretera (rpm/deb/dmg/whl/jar/pex/wasm)

Relacja z `x eget fit`: fit jest na slot (jeden asset na slot), assetfit jest na asset (jedna etykieta na asset). Ta sama wersja, inny przekrój.

Domyślny yml to płaska tablica (te same pola co tsv). `--verbose` zawija go pod `eget/collectedAt/assets[]`.

Dla narzędzi statystycznych: pokrycie na asset — które projekty dostarczają jakie runtime, które mają binaria uniwersalne itd.
:::


## Przykłady

Oznacz każdy asset ripgrep jego fit (slot platformy)

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip udostępnia .msi i .tar.xz, każdy oznaczony jako platforma lub runtime

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng dostarcza .wasm (oznaczone runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

płaska tablica yml (te same pola co tsv)

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

yml opakowany (eget/collectedAt + assets[])

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## Użycie

```sh
x eget assetfit [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-t`, `--tag` | Określ znacznik wersji wydania |
| `--pre-release` | Zezwól na wersje wstępne (tylko gdy nie podano --tag) |
| `--verbose` | yml używa koperty (eget/collectedAt + assets[]) zamiast płaskiej tablicy |

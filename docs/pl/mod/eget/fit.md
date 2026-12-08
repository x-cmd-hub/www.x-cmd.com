---
url: /pl/mod/eget/fit.md
---
# x eget fit

Kierowanie do najlepszego assetu dla każdego slotu (platform/* + runtime/*)


::: tip Jeden wiersz na slot: `platform/<os>/<arch>` (6 slotów: darwin/linux/win × arm64/x64),
plus `runtime/<type>` (niezależne od platformy: pex whl jar pyz js sh py crate wasm),

plus `runtime/<type>/<x64|arm64>` (związane z systemem: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node).

Puste sloty są pomijane (brak wiersza dla slotu, którego projekt nie dostarcza). Każdy slot runtime wybiera najmniejszy asset.

Punktacja: platform/* używa BISCORING (0-100+, próg=5); runtime/* jest stałe na 0.

Odwrotność `x eget assetfit`: assetfit działa na poziomie assetów (jedna etykieta na asset), fit na poziomie slotów (jeden asset na slot).

To tylko diagnostyka — nie wpływa na `download` / `use` / `snap` / `resolve`.
:::


## Przykłady

Najlepszy asset ripgrep w 6 platformach + slotach runtime

```sh
x eget fit BurntSushi/ripgrep
```

Brakujące platformy w h5i (puste sloty są pomijane)

```sh
x eget fit h5i-dev/h5i
```

Wyjście yml (zagnieżdżone pod eget/collectedAt, dla narzędzi statystycznych)

```sh
x eget fit --yml BurntSushi/ripgrep
```

## Użycie

```sh
x eget fit [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-t`, `--tag` | Wskaż tag wersji wydania |
| `--pre-release` | Zezwól na wersje wstępne (tylko gdy nie podano --tag) |

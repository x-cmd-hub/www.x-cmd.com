---
url: /de/mod/eget/fit.md
---
# x eget fit

Routing zum besten Asset pro Slot (platform/* + runtime/*)


::: tip Eine Zeile pro Slot: `platform/<os>/<arch>` (6 Slots: darwin/linux/win × arm64/x64),
plus `runtime/<type>` (plattformübergreifend: pex whl jar pyz js sh py crate wasm),

plus `runtime/<type>/<x64|arm64>` (OS-gebunden: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node).

Leere Slots werden verworfen (keine Zeile für Slots, die das Projekt nicht ausliefert). Jeder Runtime-Slot wählt das kleinste Asset.

Bewertung: platform/* nutzt BISCORING (0-100+, Schwellenwert=5); runtime/* ist fest auf 0.

Das Gegenstück zu `x eget assetfit`: assetfit arbeitet pro Asset (ein Label je Asset), fit arbeitet pro Slot (ein Asset je Slot).

Reine Diagnose — beeinflusst `download` / `use` / `snap` / `resolve` nicht.
:::


## Beispiele

Bestes Asset von ripgrep über 6 Plattformen + Runtime-Slots

```sh
x eget fit BurntSushi/ripgrep
```

Fehlende Plattformen von h5i (leere Slots werden verworfen)

```sh
x eget fit h5i-dev/h5i
```

yml-Ausgabe (unter eget/collectedAt verschachtelt, für Statistikwerkzeuge)

```sh
x eget fit --yml BurntSushi/ripgrep
```

## Verwendung

```sh
x eget fit [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-t`, `--tag` | Release-Versions-Tag angeben |
| `--pre-release` | Vorabversionen zulassen (nur wenn --tag nicht angegeben ist) |

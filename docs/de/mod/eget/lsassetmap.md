---
url: /de/mod/eget/lsassetmap.md
---
# x eget lsassetmap

Den besten Kandidaten je Plattform als TSV ausgeben (unabhängige Diagnose – ändert die Download-Auswahl nicht)


::: tip Gleiches Release-JSON wie bei `x eget lsasset`, gibt aber nur 6 Zeilen aus (darwin/linux/win × arm64/amd64), je Plattform das, was „eget auf dieser Plattform wählen würde". Leere Slots bedeuten, dass kein Asset dieser Plattform den Schwellwert überschritten hat.
Unterschied zu `lsasset`: lsasset listet jedes rohe Asset; lsassetmap listiert das beste je Plattform. Die Asset-Auswahl in `resolve` / `download` / `use` / `snap` bleibt unberührt – es ist eine schreibgeschützte Diagnose.

Anwendungsfall: Wenn der beste Score der aktuellen Plattform verdächtig niedrig ist (knapp über 5), prüfen, ob die anderen deutlich höher liegen – ein Zeichen für ein falsches `--system` oder eine Lücke beim Anbieter.
:::


## Beispiele

Bestes Asset von ripgrep über 6 Plattformen hinweg ansehen

```sh
x eget lsassetmap BurntSushi/ripgrep
```

Erkennen, für welche Plattformen h5i kein Asset bereitstellt

```sh
x eget lsassetmap h5i-dev/h5i
```

Karte für 6 Plattformen zu einem bestimmten Tag

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## Verwendung

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Versionstag des Releases angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--pre-release` | Vorabversionen zulassen (nur wenn --tag nicht angegeben ist) |

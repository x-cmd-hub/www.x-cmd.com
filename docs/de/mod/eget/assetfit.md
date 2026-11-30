---
url: /de/mod/eget/assetfit.md
---
# x eget assetfit

Ansicht pro Asset – jedes Asset mit seinem fit-Label versehen


::: tip Eine Zeile pro Asset, mit einem einzelnen fit-Label (nicht mit `+` zusammengefügte Multi-Labels).
Drei Label-Formen:
  - `platform/<os>/<arch>` — einzelne Plattform (z. B. `platform/darwin/arm64`)
  - `platform/<os>/universal` — echte Fat-/Universal-Binärdatei (der Name enthält das Token `universal` oder beide Arch-Tokens)
  - `runtime/<type>` oder `runtime/<type>/<arch>` — Paket-/Interpreter-Format (rpm/deb/dmg/whl/jar/pex/wasm)

Verhältnis zu `x eget fit`: fit ist pro Slot (ein Asset pro Slot), assetfit ist pro Asset (ein Label pro Asset). Gleiche Release, andere Zuschnitte.

Standard-yml ist ein flaches Array (gleiche Felder wie tsv). `--verbose` kapselt es unter `eget/collectedAt/assets[]`.

Für Stat-Werkzeuge: Abdeckung pro Asset — welche Projekte welche Runtimes ausliefern, welche Universal-Binärdateien haben usw.
:::


## Beispiele

Jedes ripgrep-Asset mit seinem fit (Plattform-Slot) kennzeichnen

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip liefert .msi und .tar.xz, jedes als Plattform oder Runtime markiert

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng liefert .wasm (gekennzeichnet als runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

flaches yml-Array (gleiche Felder wie tsv)

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

yml mit Hülle (eget/collectedAt + assets[])

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## Verwendung

```sh
x eget assetfit [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-t`, `--tag` | Versionstag des Releases angeben |
| `--pre-release` | Vorabversionen zulassen (nur wenn --tag nicht angegeben ist) |
| `--verbose` | yml verwendet eine Hülle (eget/collectedAt + assets[]) statt eines flachen Arrays |

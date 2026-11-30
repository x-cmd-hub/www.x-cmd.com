---
url: /de/mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

BISCORING (bidirektionales Plattform-übergreifendes Scoring) ausführen — zählt nur Assets, die für die Zielplattform bestimmt sind, und lehnt Fallbacks mit hartem Konflikt ab


::: tip Gleiche Form wie `detect-test`, verwendet aber BISCORING: jedes Asset wird gegen alle 6 Plattformen bewertet; ein Kandidat für die Zielplattform zählt nur, wenn sein Score auf dieser Plattform dem plattformübergreifenden Maximum entspricht (das Asset wurde für diese Plattform KONZIPIERT).
Für Fälle, in denen Upstream kein Binärprogramm ausgeliefert hat (z. B. h5i auf darwin/amd64), liefert die Bewertung einer einzelnen Plattform einen Fallback mit Score 5 und hartem Konflikt; scoring2 schlägt korrekt fehl und macht die Lücke im Upstream sichtbar.

Der Standardalgorithmus für `x eget download` / `resolve` ist weiterhin scoring; setzen Sie `___X_CMD_EGET_DETECT_MODE=scoring2`, um zu wechseln.
:::


## Beispiele

BISCORING-Ergebnis für h5i ansehen (sollte auf Intel Mac fehlschlagen)

```sh
x eget detect-scoring2 h5i-dev/h5i
```

BISCORING auf darwin/arm64 (sollte aarch64-apple-darwin wählen)

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## Verwendung

```sh
x eget detect-scoring2 [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Zielplattform (Standard: aktuelles System) |
| `-t`, `--tag` |  | Release-Versions-Tag angeben |

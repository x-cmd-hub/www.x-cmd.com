---
url: /de/mod/repo/card.md
---
# x repo card

Repo-Scorecard erzeugen: 1 GraphQL (mit 24 aliasten Search-Zählern + Gesamtzahlen) + 1 REST /stats/commit_activity, Standard --auto (TTY-Tabelle / Pipe-YAML), nur über API, kein lokaler Klon wird berührt


::: tip
`--verbose` delegiert an `x repo loc`: Im TTY wird dieselbe Tabelle hinter der Scorecard angehängt, im YAML folgen `loc:` / `locTotal:` / `locPath:` (umbenannt, damit nichts mit dem eigenen `total:` der Karte kollidiert). Ohne die Option bleibt card strikt API-only und berührt nie die Festplatte.
:::

::: tip
Keine Abhängigkeit von einem lokalen Klon: head / lastCommit / Commit-Zahlen stammen sämtlich aus der GitHub-API, sodass die Karte auch für noch nicht geklonte Repos läuft — ein vorheriges `x repo <id>` ist nicht nötig.
:::

::: tip
Die Pipe-/Umleitungsausgabe ist rohes YAML; YAML 1.2 ist für diese Skalarfelder eine Obermenge von JSON, sodass sich nachgelagert mit `yq` extrahieren lässt, z. B. `x repo card x-cmd/install | yq '.popularity'`.
:::

::: tip
YAML-Abschnitte: `about:` (Beschreibung / Lizenz / Homepage / head / neueste Version / Erhebungszeitpunkt), `timeline:` (Erstellung / letzter Commit / Datum des letzten Releases), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (linguist-Bytes), `recent:` (Anzahlen für release / gemergte PRs / offene PRs / geschlossene Issues / offene Issues / Commits über die Fenster 30d / 60d / 90d / 180d / 360d / 720d), `total:` (dieselben sechs Kennzahlen über die gesamte Historie des Repos).
:::

::: tip
**Die fensterbasierten Kennzahlen lesen**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` filtern sämtlich nach dem **Erstellungszeitpunkt** (`created:>since`), während offen / gemergt / geschlossen den Zustand **zum Abfragezeitpunkt** wiedergibt, nicht einen Schnappschuss am Fensterende. `last180d openPR: 47` bedeutet also: "47 der in den letzten 180 Tagen eröffneten PRs sind jetzt noch offen", nicht "vor 180 Tagen gab es 47 offene PRs". Folgen: `openPR` / `openIssue` messen den Rückstand, nicht den Fluss — sie steigen monoton mit der Fensterlänge und konvergieren auf den aktuellen Gesamtwert offener Einträge (die Zeile `total:`); und `mergedPR + openPR + geschlossen-ohne-Merge = im Fenster erstellte PRs`, wobei sich die drei gegenseitig ausschließen, aber nicht erschöpfend sind.
:::

::: tip
**GitHub-Authentifizierung**: card braucht ein Token, um zuverlässig zu laufen (anonymes GraphQL ist auf 60 Anfragen/Stunde begrenzt). Reihenfolge der Token-Auflösung: `gh auth token`, dann `$GH_TOKEN`, dann `$GITHUB_TOKEN`.
:::


## Beispiele

Grundlegend: --auto als Standard erzeugt im TTY eine farbige Tabelle, in Pipe/Umleitung YAML (6 feste Fenster plus eine Summenzeile)

```sh
x repo card jqlang/jq
```

Mit Zeilenzahlen: hängt das Ergebnis von x repo loc an (der einzige Weg, der die Festplatte berührt)

```sh
x repo card --verbose jqlang/jq
```

Den popularity-Abschnitt mit yq extrahieren

```sh
x repo card x-cmd/install | yq '.popularity'
```

Als YAML speichern: --yml erzwingt rohe Ausgabe, per Umleitung in eine Datei für nachgelagerte Werkzeuge

```sh
x repo card --yml x-cmd/install > card.yml
```

## Verwendung

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--days` |  | Ein zusätzliches Statistikfenster über N Tage hinzufügen (Standard 90; die Fenster 30/60/180/360/720 sind immer vorhanden, doppelte Werte werden zusammengefasst) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tty` | Ausgabe als farbige Tabelle erzwingen |
| `--yml` | Rohe YAML-Ausgabe erzwingen |
| `--auto` | Ausgabeformat automatisch wählen (Standard; TTY -&gt; --tty, Pipe/Umleitung -&gt; --yml) |
| `--verbose`, `-v` | Die Zeilenzahlen von x repo loc anhängen (klont/aktualisiert das Repo — der einzige Pfad von card, der die Festplatte berührt) |
| `-h` | Hilfe zu card anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | Repo-id (z. B. x-cmd/install); akzeptiert owner/repo, gh/owner/repo, github.com/owner/repo; ein abschließendes @wtname wird entfernt |


### x repo card id

Repo-id (z. B. x-cmd/install); akzeptiert owner/repo, gh/owner/repo, github.com/owner/repo; ein abschließendes @wtname wird entfernt


- **Verwendung**:

```sh
x repo card id
```
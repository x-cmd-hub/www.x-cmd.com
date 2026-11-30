---
url: /de/mod/repo/pulse.md
---
# x repo pulse

Eine TSV mit 9 Spalten als Kennzahlen-Schnappschuss (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) für 53 historische Bucket-Daten (10 jährliche + 12 monatliche + 31 tägliche) im TTY ausgeben und an ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv anhängen


::: tip
Gegenüber `x repo card`: card liefert fensterbasierte Deltas (z. B. in den letzten 30 T hinzugekommene PRs); pulse liefert Momentaufnahmen zu historischen Zeitpunkten. card = Differenz, pulse = Zeitreihe.
:::

::: tip
Funktioniert mit jedem Repo (Eigentümer nicht erforderlich). GraphQL ist in 6 Round-Trips aufgeteilt (4 Suchgruppen + Metadaten); ein Rebuild kostet rund 6 HTTP-Anfragen. Im Anhänge-Modus wird nur die heutige Zeile ausgegeben.
:::

::: tip
Die Spalte `commit` ist derzeit ein 0-Platzhalter (der Abruf von /stats/commit_activity wurde in dieser Umstellung zurückgestellt). Eine eigene Aufgabe wird sie anschließen.
:::

::: tip
Datei fehlt = Rebuild-Modus; Datei vorhanden = Anhänge-Modus. Wird dasselbe Datum erneut angehängt, bleibt die bestehende Zeile erhalten (Deduplizierung).
:::


## Beispiele

Erster Lauf: Rebuild-Modus, schreibt 53 Bucket-Datums-Schnappschüsse

```sh
x repo pulse x-bash/repo
```

Weitere Läufe: Anhänge-Modus, eine Zeile mit dem heutigen Schnappschuss hinzufügen

```sh
x repo pulse x-bash/repo
```

Funktioniert auch bei fremden Repos: Schnappschüsse werden aus Deltas der Search-API abgeleitet

```sh
x repo pulse BurntSushi/ripgrep
```

## Verwendung

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h` | Hilfe zu pulse anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | Repo-id (z. B. x-cmd/install); akzeptiert owner/repo, gh/owner/repo, github.com/owner/repo; ein abschließendes @wtname wird entfernt |


### x repo pulse id

Repo-id (z. B. x-cmd/install); akzeptiert owner/repo, gh/owner/repo, github.com/owner/repo; ein abschließendes @wtname wird entfernt


- **Verwendung**:

```sh
x repo pulse id
```
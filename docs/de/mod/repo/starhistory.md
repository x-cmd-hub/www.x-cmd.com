---
url: /de/mod/repo/starhistory.md
---
# x repo starhistory

Eine TSV mit der Star-Historie (date	count) im TTY ausgeben und an ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv anhängen


::: tip
In eigenen Repos: vollständiger Stargazer-Durchlauf, Gruppierung nach starredAt-Datum, maximaler Index je Datum — rekonstruiert die gesamte Historie. In fremden Repos erfolgt automatisch ein Rückfall: Es wird nur der aktuelle stargazer_count plus das heutige Datum erfasst; weitere Läufe bauen die Zeitreihe auf.
:::

::: tip
Datei fehlt = Rebuild-Modus; Datei vorhanden = Anhänge-Modus (aktuellen stargazer_count holen und eine Zeile für heute hinzufügen). Mehrfaches Anhängen am selben Datum behält den höchsten Wert.
:::


## Beispiele

Erster Lauf: Rebuild-Modus, vollständiger Stargazer-Durchlauf, gesamte Historie in TTY und Datei schreiben

```sh
x repo starhistory x-bash/repo
```

Weitere Läufe: Anhänge-Modus, eine Zeile mit dem heutigen stargazer_count hinzufügen

```sh
x repo starhistory x-bash/repo
```

Rebuild erzwingen (bestehende Datei überschreiben)

```sh
x repo starhistory --rebuild x-bash/repo
```

## Verwendung

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--rebuild` | Vollständigen Stargazer-Durchlauf erzwingen und die Datei neu aufbauen (unter Überschreiben von ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv); ohne die Option wird angehängt |
| `-h` | Hilfe zu starhistory anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | Repo-id (z. B. x-cmd/install); akzeptiert owner/repo, gh/owner/repo, github.com/owner/repo; ein abschließendes @wtname wird entfernt |


### x repo starhistory id

Repo-id (z. B. x-cmd/install); akzeptiert owner/repo, gh/owner/repo, github.com/owner/repo; ein abschließendes @wtname wird entfernt


- **Verwendung**:

```sh
x repo starhistory id
```
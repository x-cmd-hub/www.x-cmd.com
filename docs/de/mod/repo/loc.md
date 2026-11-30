---
url: /de/mod/repo/loc.md
---
# x repo loc

Codezeilen im lokalen Klon zählen (tokei)


::: tip
Arbeitsteilung mit `x repo card`: card arbeitet ausschließlich über die API und berührt nie die Festplatte; loc ist der einzige Weg, der klont/aktualisiert und einen Arbeitsbaum liest. Auch die Sprachstatistiken messen unterschiedliche Dinge — cards `language:` sind **Byte**-Werte von GitHub linguist im Default-Branch, loc sind **physische Zeilen** im lokalen Baum. linguist überspringt vendored/generated Pfade, die tokei mitzählt, weshalb die beiden Werte zwangsläufig abweichen.
:::

::: tip
`total.code` ist tokies eigene Gesamtsumme und ist **nicht** gleich der Summe der Sprachzeilen: in andere Dateien eingebetteter Code (umschlossene Blöcke in Markdown, ...) zählt zur Gesamtsumme, aber nicht zur Wirtssprache. Die Gesamtsumme ist die ehrliche Antwort auf „wie viele Zeilen hat dieses Repo", daher wird sie unverändert ausgegeben statt durch die ordentlichere wirkende Summe ersetzt.
:::

::: tip
Ein schmutziger Arbeitsbaum lässt die Aktualisierung scheitern (der Merge wird blockiert). Das ist kein Fehler: Der Baum wird so gezählt, wie er auf der Platte liegt, im YAML kommt eine Zeile `stale: true` hinzu und der Tabellenkopf wird mit `(not refreshed)` vermerkt. Die Form `<id>@<wtname>` löst überhaupt keine Aktualisierung aus — sie zählt den Worktree so, wie er ist.
:::


## Beispiele

Grundlegend: --auto als Standard erzeugt im TTY eine farbige Tabelle, in Pipe/Umleitung YAML

```sh
x repo loc jqlang/jq
```

Die Summe extrahieren: code / comments / blanks / files via yq

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

Einen Worktree zählen: @&lt;wtname&gt; spricht den Baum direkt an und überspringt die Aktualisierung

```sh
x repo loc x-bash/repo@feat~auth
```

## Verwendung

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tty` | Ausgabe als farbige Tabelle erzwingen |
| `--yml` | Rohe YAML-Ausgabe erzwingen |
| `--auto` | Ausgabeformat automatisch wählen (Standard; TTY -&gt; --tty, Pipe/Umleitung -&gt; --yml) |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | Repo-id; wird wie bei allen anderen x repo-Unterbefehlen aufgelöst — owner/repo, gh/owner/repo, eine unscharfe Abfrage mit führendem / oder &lt;id&gt;@&lt;wtname&gt; zum Ansprechen eines Worktrees |


### x repo loc id

Repo-id; wird wie bei allen anderen x repo-Unterbefehlen aufgelöst — owner/repo, gh/owner/repo, eine unscharfe Abfrage mit führendem / oder &lt;id&gt;@&lt;wtname&gt; zum Ansprechen eines Worktrees


- **Verwendung**:

```sh
x repo loc id
```
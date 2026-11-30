---
url: /de/mod/bfind.md
---
# x bfind

Breitensuche mit denselben Prune-Regeln wie x find, flache Ergebnisse zuerst, ideal für schrittweises Erkunden


::: tip
Teilt das dreidimensionale Prune-Modell mit x find: (1) versteckte Verzeichnisse, (2) Projektnoise, (3) HOME-Plattformverzeichnisse. Details siehe x find --help.
:::

::: tip
Die Standardtiefe beträgt 3. Mit --depth tiefer suchen. Bei git-Projekten sind git ls-files und git grep vorzuziehen.
:::


## Beispiele

BFS-Suche im aktuellen Verzeichnis (Standard 3 Ebenen)

```sh
x bfind .
```

Suche über 5 Ebenen

```sh
x bfind --depth 5 .
```

Alle Ergebnisse anzeigen

```sh
x bfind --all .
```

vendor und target ausschließen, .go-Dateien finden

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

HOME-Suche, HOME-Prune deaktivieren

```sh
x bfind --no-homeprune ~
```

Alle drei Dimensionen aus, rohes find (BFS-Modus)

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

DFS-Ausgabe von find in BFS-Reihenfolge umwandeln

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

x find-Ergebnisse nach Tiefe neu sortieren

```sh
x find . -type f | x bfind --dfs2bfs
```

Mit grep gefundene Dateien flach zuerst auflisten

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bfind --dfs2bfs](/de/mod/bfind/--dfs2bfs.md) | DFS-Pfade von stdin in BFS-Reihenfolge umsortieren |

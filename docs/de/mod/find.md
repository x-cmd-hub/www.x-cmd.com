---
url: /de/mod/find.md
---
# x find

100 % kompatibel mit nativen find-Ausdrücken, schneidet Rauschverzeichnisse automatisch ab, um die Suche zu beschleunigen. Versteckte Verzeichnisse sowie node_modules und __pycache__ werden standardmäßig ausgeschlossen. Wenn das Suchwurzelverzeichnis $HOME ist, werden Plattformverzeichnisse automatisch ausgeschlossen, um Berechtigungsdialoge zu vermeiden.


::: tip
Hinweis! Drei Prune-Dimensionen: (1) Versteckte Verzeichnisse — die Hauptquelle des Rauschs. Regel für .* per Pauschale, --unhide nimmt bestimmte Verzeichnisse aus; (2) Projektrauschen — standardmäßig nur node_modules und __pycache__, --prune ergänzt weitere; (3) HOME — Plattformverzeichnisse werden automatisch ausgeschlossen (macOS: Applications, Library usw.), um Berechtigungsdialoge zu vermeiden; nur aktiv, wenn das Startwurzelverzeichnis $HOME ist, --no-homeprune deaktiviert.
:::

::: tip
--prune und --unhide unterstützen den Trenner : für mehrere Werte: --prune vendor:venv entspricht --prune vendor --prune venv.
:::

::: tip
In Git-Projekten sind git ls-files und git grep wegen der indizierten Suche vorzuziehen. Für eine Suche über das ganze System verwenden Sie mdfind (macOS) oder locate (Linux).
:::

::: tip
Verwenden Sie x bfind für eine BFS-Suche (Breitensuche) — sie teilt sich dieselben Prune-Regeln, die Ergebnisse sind nach Tiefe sortiert (flache zuerst). Standardtiefe 3, mit -d anpassbar.
:::

::: tip
Prinzip: find ROOT ! \( [Steuerung versteckter Verzeichnisse] -prune -o &lt;Element1&gt; -prune -o &lt;Element2&gt; -prune ... \) [Benutzerausdruck]. Die drei Dimensionen sind ein Denkmodell — --prune akzeptiert jeden Verzeichnisnamen, auch versteckte, und erzeugt eine eigene Prune-Bedingung. Richten sich --unhide und --prune auf dasselbe versteckte Verzeichnis, wird es trotzdem ausgeschlossen.
:::


## Beispiele

.ts-Dateien durchsuchen (versteckte Verzeichnisse und Rauschen werden automatisch ausgeschlossen)

```sh
x find . -name "*.ts"
```

.vscode und .claude beibehalten, nach json suchen

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

Build- und release-Verzeichnisse zur Ausschlussliste hinzufügen

```sh
x find --prune build:release -- . -name "*.go"
```

In HOME nach json suchen, HOME-Ausschluss deaktivieren

```sh
x find --no-homeprune ~ -name "*.json"
```

Prune-Liste zurücksetzen, build- und release-Verzeichnisse ausschließen

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

Alle drei Dimensionen ausgeschaltet, gleichwertig zu rohem find

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## Verwendung

```sh
x find
```
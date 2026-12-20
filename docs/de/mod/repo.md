---
url: /de/mod/repo.md
---
# x repo

Einheitliche Pfade für Code-Repository-Klone für KI-Agenten (Standard ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, agentenübergreifend geteilt)


::: tip
Sofern der Benutzer etwas anderes vorgibt oder eine bestehende Konvention greift, werden neue Klone im Standard-Layout abgelegt — das ermöglicht die Wiederverwendung zwischen Agenten, die Auffindbarkeit über `x repo` und eine spätere Beschleunigung durch Synchronisierung bzw. gemeinsamen Cache.
:::

::: tip
Ohne Format-Flag öffnet ein interaktives Terminal die csv-App; Pipe oder Umleitung liefert TSV.
:::

::: tip
Das bare-Repo hält den Remote-Stand (refs/remotes/origin/*), die Worktrees den lokalen Stand (refs/heads/*); update fetcht in erstere, fast-forwardt jeden Worktree und pusht dessen Branch zum Remote; bei einem Worktree mit lokalen Änderungen wird vorher gefragt (ohne Terminal wird der Push übersprungen und gemeldet).
:::

::: tip
In tmux öffnen: `x repo t <id>` oder `x tmux repo <id>`. Die Session heißt `<provider>/<owner>/<name>` (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## Beispiele

Standard: auflösen, dann in das lokale Repository wechseln; klont nach, falls es fehlt

```sh
x repo x-bash/repo
```

Beispiel: alle geklonten Repositories auflisten

```sh
x repo ls
```

Rohpfade: Format provider/org/repo, gut für Skripte

```sh
x repo ls --raw
```

TSV-Format: mit Kopfzeilen, gut zum Weiterleiten und für awk

```sh
x repo ls --tsv
```

CSV-Format: geeignet für Tabellenkalkulation und Datenbankimport

```sh
x repo ls --csv
```

owner/name auf den lokalen Pfad auflösen (owner enthält sh, name enthält re)

```sh
x repo which sh/re
```

which im Fuzzy-Modus: ein führendes / läuft über fuzzywhich

```sh
x repo which /sh/re
```

which im wt-Modus: @&lt;wtname&gt; löst direkt zum Worktree-Pfad auf (wtname kann Branch / Tag / SHA / Agent-Name / Issue-ID sein)

```sh
x repo which x-bash/repo@feat~auth
```

Explizites cd: entspricht dem Standard x repo &lt;name&gt;

```sh
x repo cd x-bash/repo
```

Kürzel für fresh: auflösen, dann im fresh-Editor öffnen

```sh
x repo fe x-bash/repo
```

Kürzel für code: auflösen, dann in vscode öffnen; klont nach, falls es fehlt

```sh
x repo c x-bash/repo
```

Kürzel für tmux: Session :gh/x-bash/repo öffnen (oder anlegen)

```sh
x repo t x-bash/repo
```

Stapelbetrieb: jede id auflösen und nacheinander klonen bzw. aktualisieren

```sh
x repo update x-bash/repo x-bash/brew
```

Arbeitsbereich für mehrere Repos einrichten: jede id klonen bzw. aktualisieren und die aufgelösten Pfade für ../&lt;sibling&gt;-Verweise ausgeben

```sh
x repo prepare x-bash/repo x-bash/wsl
```

Repo-Scorecard: 1 GraphQL (mit 16 aliasten Search-Zählern) + 1 REST /stats/commit_activity, gibt about/timeline/popularity/language/recent aus, vollständig API-gesteuert — kein lokaler Klon wird berührt

```sh
x repo card x-cmd/install
```

Scorecard plus Zeilenzahlen: hängt die CODE-Tabelle von loc hinter der Karte an (klont/aktualisiert das Repo)

```sh
x repo card --verbose jqlang/jq
```

Zeilenzahlen: klonen bzw. aktualisieren, dann mit tokei zählen; Code/Kommentare/Leerzeilen/Dateien je Sprache nach Code sortiert

```sh
x repo loc jqlang/jq
```

Standardform: Worktree auf Branch feat/auth anlegen oder anbinden (falls der Branch fehlt, neu aus HEAD, sonst anbinden)

```sh
x repo wt x-bash/repo feat/auth
```

Alle Worktrees des Repos auflisten (bare + Standard-wt + zusätzliche)

```sh
x repo wt ls x-bash/repo
```

Sauberes Entfernen (git worktree remove; das worktrees/-Register des bare bleibt synchron)

```sh
x repo wt rm x-bash/repo feat/auth
```

Einen wt-Pfad wiederverwenden: x repo which &lt;id&gt;@&lt;wtname&gt; löst direkt zum Worktree auf

```sh
x repo which x-bash/repo@feat~auth
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo ls](/de/mod/repo/ls.md) | Alle geklonten Code-Repositories auflisten |
| [x repo which](/de/mod/repo/which.md) | owner/name oder provider/owner/name in einen lokalen Klonpfad auflösen (ein führendes / nutzt fuzzywhich für die unscharfe Suche) |
| [x repo cd](/de/mod/repo/cd.md) | Auflösen und dann in den lokalen Repo-Pfad wechseln (klont nach, falls es fehlt) |
| [x repo fresh](/de/mod/repo/fresh.md) | Auflösen und dann das lokale Repo im fresh-Editor öffnen |
| [x repo code](/de/mod/repo/code.md) | Auflösen und dann das lokale Repo in vscode öffnen (klont nach, falls es fehlt) |
| [x repo tmux](/de/mod/repo/tmux.md) | Auflösen und dann eine tmux-Session öffnen (Namensgebung wie bei x tmux repo; siehe Tipp) |
| [x repo update](/de/mod/repo/update.md) | Jede id auflösen; bei vorhandenem lokalen Klon alle Worktrees aktualisieren und deren Branch zum Remote pushen, sonst klonen; akzeptiert mehrere ids |
| [x repo prepare](/de/mod/repo/prepare.md) | Lokalen Arbeitsbereich für mehrere Repos vorbereiten; jede id klonen bzw. aktualisieren und die aufgelösten Pfade ausgeben |
| [x repo card](/de/mod/repo/card.md) | Repo-Scorecard erzeugen: 1 GraphQL (mit 24 aliasten Search-Zählern + Gesamtzahlen) + 1 REST /stats/commit_activity, Standard --auto (TTY-Tabelle / Pipe-YAML), nur über API, kein lokaler Klon wird berührt |
| [x repo starhistory](/de/mod/repo/starhistory.md) | Eine TSV mit der Star-Historie (date	count) im TTY ausgeben und an ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv anhängen |
| [x repo pulse](/de/mod/repo/pulse.md) | Eine TSV mit 9 Spalten als Kennzahlen-Schnappschuss (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) für 53 historische Bucket-Daten (10 jährliche + 12 monatliche + 31 tägliche) im TTY ausgeben und an ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv anhängen |
| [x repo init](/de/mod/repo/init.md) | Ein bare-Repo von uninitialisiert auf initialisiert bringen: das bare-Repo bei Bedarf anlegen (fernklonen, wenn erreichbar, sonst lokal anlegen), eine minimale README erzeugen, committen, nach main pushen und dann den Standard-Worktree anhängen |
| [x repo rm](/de/mod/repo/rm.md) | Ein Repo entfernen: zuerst alle Worktrees mit git worktree remove, dann das bare-Repo (gefährlich - das bare-Repo enthält die einzige Kopie der Commits) |
| [x repo loc](/de/mod/repo/loc.md) | Codezeilen im lokalen Klon zählen (tokei) |
| [x repo wt](/de/mod/repo/wt.md) | Worktrees verwalten: anlegen oder anbinden (Standard), explizit anlegen, auflisten (ls), entfernen (rm); eine dünne Hülle auf Worktree-Ebene, führt weder fetch noch merge aus |

---
url: /de/mod/git.md
---
# x git

Erweitertes Modul für das verteilte Versionskontrollsystem Git.

Bietet erweiterte Funktionen für die Branch-Verwaltung, Konfigurationsverwaltung,

Teil-Repository-Verwaltung, Synchronisierungsoperationen sowie die Integration mit

GitHub/GitLab-Plattformen.



**Wichtigste Funktionen:**
- Schnelles Klonen: Unterstützung der Kurzformen :gh/:gt/:gl mit automatischer Owner-Vervollständigung
- Branch-Verbesserungen: Branches schnell erstellen, kopieren und löschen
- Teil-Repository: Sparse-Checkout-Verwaltung für große Repositorys
- Stapelverarbeitung: push/pull/track über mehrere Repositorys hinweg ausführen
- Dienstleister: Für das chinesische Netz optimierte Proxy-Konfiguration


::: tip **Klon-Kürzel:**
- `x git clone :gh/user/repo` → GitHub-Repository klonen
- `x git clone :gt/user/repo` → Gitee-Repository klonen
- `x git clone repo` → Mit Standard-Owner klonen



**cl vs. clone:**
- `cl`: schlankes Klonen, überspringt große LFS-Dateien, gut zum schnellen Durchsuchen
- `clone`: vollständiges Klonen mit allen Optionen, gitconfig wird danach automatisch angewendet



**Häufige Kürzel:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = verbesserter Commit-Befehl
- `x git pp` = `git pull && git push`
:::


## Beispiele

Beispiel: GitHub-Repository klonen (mit der Kurzform :gh)

```sh
x git clone :gh/x-cmd/x-cmd
```

Beispiel: Gitee-Repository klonen (mit der Kurzform :gt)

```sh
x git clone :gt/x-cmd/x-cmd
```

Beispiel: schlankes Klonen, große LFS-Dateien überspringen

```sh
x git cl :gh/x-cmd/x-cmd
```

Beispiel: Arbeitsbaumstatus anzeigen

```sh
x git status
```

Beispiel: alle Dateien hinzufügen und committen

```sh
x git a && x git ac 'fix: bug'
```

Beispiel: alle Branches auflisten

```sh
x git branch ls
```

Beispiel: Sparse-Clone, lädt nur das oberste Verzeichnis

```sh
x git part clone :gh/x-cmd/x-cmd
```

Beispiel: Proxy für die Optimierung des chinesischen Netzes einrichten

```sh
x git sp setup localhost:9999
```
## Einführung



Das git-Modul baut auf dem git-Befehl auf und soll durch zusätzliche Funktionen das Erlebnis beim Gebrauch von git auf der Kommandozeile verbessern.


- **Kompatibilität**: Das git-Modul übernimmt die Bedienung des git-Befehls und stellt damit die Kompatibilität zum nativen git-Befehlssystem sicher.
- **Bequemlichkeit**: Es bietet zusätzliche gekapselte Befehle, die auf Einfachheit und Lesbarkeit ausgelegt sind, und verbindet sie mit der Vervollständigung der interaktiven Shell. So kannst du gängige, komplexere Operationen und das Abrufen von Informationen bequem erledigen.

## Verwendung

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert den Befehl `git` und dessen Optionen |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | so ausführen, als wurde git im angegebenen Pfad gestartet |
| `-c` &lt;name=value&gt; |  | Konfigurationsparameter an den Befehl übergeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--paginate`, `-p` | Ausgabe an einen Pager leiten |
| `--no-pager`, `-P` | Ausgabe nicht an einen Pager leiten |
| `--no-replace-objects` | Ersatz-Refs nicht zum Ersetzen von git-Objekten verwenden |
| `--bare` | $PWD als Repository verwenden |
| `--version` | Versionsinformationen anzeigen |
| `--man-path` | manpath der Manualseiten dieser git-Version ausgeben und beenden |
| `--info-path` | Pfad der installierten Infodateien ausgeben und beenden |
| `--help`, `-h` | Hilfenachricht anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x git sp](/de/mod/git/sp.md) | Vor allem zur Optimierung des Zugriffs auf Bitbucket, Codeberg, GitHub und GitLab in China, einschließlich der Einrichtung von Kurznamen und der Konfiguration von Proxys |
| [x git b](/de/mod/git/b.md) | Verbesserter Branch-Manager |
| [x git cfg](/de/mod/git/cfg.md) | git-Konfigurationsmanager |
| [x git part](/de/mod/git/part.md) | Teil-Repository-Verwaltung |
| [x git si](/de/mod/git/si.md) | committen und pushen |
| [x git ci](/de/mod/git/ci.md) | Änderungen am Repository aufzeichnen, mit optionaler KI-generierter Commit-Nachricht |
| [x git co](/de/mod/git/co.md) | Branches wechseln oder Arbeitsbaumdateien wiederherstellen |
| [x git cl](/de/mod/git/cl.md) | Schlankes Klonen, große LFS-Dateien überspringen (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/de/mod/git/clone.md) | Vollständiges Klonen mit allen Optionen, gitconfig wird nach dem Klonen automatisch angewendet |
| [x git a](/de/mod/git/a.md) | Kurzalias für `git add`. Dateiinhalte zum Index hinzufügen |
| [x git ac](/de/mod/git/ac.md) | Kurzalias für `git add . && git commit -m` |
| [x git ss](/de/mod/git/ss.md) | Kurzalias für `git status -s`. Arbeitsbaumstatus im Kurzformat ausgeben |
| [x git s](/de/mod/git/s.md) | Arbeitsbaumstatus anzeigen (Standard-Unterbefehl) |
| [x git sm](/de/mod/git/sm.md) | Kurzalias für `git submodule`. Submodule initialisieren, aktualisieren oder prüfen |
| [x git st](/de/mod/git/st.md) | Kurzalias für `git subtree`. Subtree-Referenzverwaltung |
| [x git pullr](/de/mod/git/pullr.md) | Lokales Repository aktualisieren, um mit dem Remote synchron zu bleiben |
| [x git pushr](/de/mod/git/pushr.md) | Änderungen des lokalen Repositorys an das angegebene Remote-Repository senden |
| [x git sy](/de/mod/git/sy.md) | git-Synchronisationsaktion |
| [x git last](/de/mod/git/last.md) | Neueste Protokollinformationen ausgeben |
| [x git unadd](/de/mod/git/unadd.md) | Aktuellen HEAD auf den angegebenen Zustand zurücksetzen |
| [x git is](/de/mod/git/is.md) | git-Status beurteilen |
| [x git meta](/de/mod/git/meta.md) | git-Metainformationsabfrage |
| [x git rootout](/de/mod/git/rootout.md) | Die angegebene Datei und ihre gesamte git-Historie löschen |
| [x git track](/de/mod/git/track.md) | Branch verfolgen und mit Remote-Branch verbinden |
| [x git update](/de/mod/git/update.md) | Remote-Repository abrufen oder klonen |
| [x git backup](/de/mod/git/backup.md) | Aktuelles Repository in ein anderes sichern |
| [x git all](/de/mod/git/all.md) | git-Stapelverarbeitung |
| [x git pupu](/de/mod/git/pupu.md) | git pull und git push |
| [x git push](/de/mod/git/push.md) | Branch pushen |
| [x git pull](/de/mod/git/pull.md) | Aktuellen Branch pullen |
| [x git c](/de/mod/git/c.md) | Mitgliederverwaltung im aktuellen Repository |
| [x git i](/de/mod/git/i.md) | Issue-Verwaltung im aktuellen Repository |
| [x git pr](/de/mod/git/pr.md) | PR-Verwaltung im aktuellen Repository |
| [x git info](/de/mod/git/info.md) | Informationen zum aktuellen Repository anzeigen |
| [x git lz](/de/mod/git/lz.md) | lazygit-GUI zum Committen, Mergen, Pushen sowie zum Anzeigen oder Wechseln von Branches verwenden |

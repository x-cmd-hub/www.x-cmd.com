---
url: /de/mod/gh/anyrun.md
---
# x gh anyrun

Serverloser Skript-Runner über GitHub Actions


::: info Erster Schritt (einmal pro Repository): `x gh anyrun init -r <owner/repo>`
Lädt den Workflow in das Repository hoch; dies muss vor dem ersten `run` erfolgen.
:::

::: info Lokale Skripte werden nach Erweiterung ausgeführt: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
Verwenden Sie `--` vor Inline-Befehlen. `run` wartet und gibt `output.log` aus; verwenden Sie `wait` nur mit einer Run-ID.

Führen Sie `init` nach einer Aktualisierung der Workflow-Vorlage erneut aus.
:::

::: tip Praktisch für einmalige Aufgaben, ausgehende Netzwerkprüfungen oder Skripte, die Sie lieber nicht lokal ausführen.
Der Runner ist ubuntu-latest mit bash, python3 und bun; alles andere installieren Sie in Ihrem Skript.
:::


## Beispiele

Beispiel: Einmalige Workflow-Einrichtung für ein Repository

```sh
x gh anyrun init -r <owner/repo>
```

Beispiel: Einen Inline-Shell-Befehl ausführen und die Ausgabe drucken

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Beispiel: Eine Pipeline auf einem sauberen Ubuntu-Runner ausführen

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Beispiel: Ein lokales Shell-Skript hochladen und ausführen

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Beispiel: Ein lokales Python-Skript mit python3 ausführen

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Beispiel: Eine lokale TypeScript-Datei mit bun ausführen

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Szenario: Ausführung mit dem Workflow im Branch dev

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

Szenario: Auf einen losgelösten Run warten und die Ausgabe drucken

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | anyrun-Workflow im Repository initialisieren |
| [x gh anyrun run](#x-gh-anyrun-run) | Ein Skript auf GitHub Actions ausführen |
| [x gh anyrun wait](#x-gh-anyrun-wait) | Auf den Abschluss eines Workflow-Runs warten |


### x gh anyrun init

anyrun-Workflow im Repository initialisieren



::: info Lädt `.github/workflows/x-cmd-gh-anyrun.yml` in das Ziel-Repository hoch.
Jedes Repository benötigt dies nur einmal; nach einem Update der Workflow-Vorlage in x-cmd muss `init` erneut ausgeführt werden.
:::


- **Beispiele**:

Beispiel: Einmalige Einrichtung für ein Repository

```sh
x gh anyrun init -r <owner/repo>
```

Beispiel: Workflow in einen bestimmten Branch hochladen

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

Szenario: Nach einem Update der anyrun-Workflow-Vorlage erneut hochladen

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **Verwendung**:

```sh
x gh anyrun init
```

### x gh anyrun run

Ein Skript auf GitHub Actions ausführen



::: info Erster Schritt (einmal pro Repository): `x gh anyrun init -r <owner/repo>`
Muss vor dem ersten `run` in diesem Repository ausgeführt werden.
:::

::: info Lokale Skripte werden nach Erweiterung ausgeführt: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
Verwenden Sie `--` vor Inline-Befehlen. `run` wartet und gibt `output.log` aus.
:::

::: tip Inline-Befehle werden auf dem Runner als `inline-command.sh` gespeichert und mit bash ausgeführt.
Schlägt das automatische Warten fehl, notiere dir die ausgegebene Run ID und verwende `x gh anyrun wait -r <owner/repo> <run_id>`.
:::

::: tip
Der Runner ist ubuntu-latest mit bash, python3 und bun; alles Weitere installieren Sie in Ihrem Skript.
:::


- **Beispiele**:

Beispiel: Einen Inline-Shell-Befehl ausführen

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Beispiel: Inline-Befehl mit Leerzeichen in Anführungszeichen (bleibt durchgehend erhalten)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

Beispiel: Eine Pipeline auf einem sauberen Ubuntu-Runner ausführen

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Beispiel: Ein lokales Shell-Skript hochladen und ausführen

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Beispiel: Ein lokales Python-Skript mit python3 ausführen

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Beispiel: Eine lokale TypeScript-Datei mit bun ausführen

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Beispiel: Eine lokale ESM-JavaScript-Datei mit bun ausführen

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

Szenario: Workflow aus Branch dev verwenden (nach init in diesem Branch)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Verwendung**:

```sh
x gh anyrun run <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Inline-Befehl oder Pfad zu einem lokalen Skript. Verwenden Sie `--`, um Optionen vom Befehl zu trennen |


### x gh anyrun wait

Auf den Abschluss eines Workflow-Runs warten



::: info Fragt den Run-Status alle 10 Sekunden ab, bis er abgeschlossen ist, lädt dann `x-cmd-gh-anyrun-output`
herunter und gibt `output.log` aus. `run` wartet bereits automatisch; nutzen Sie `wait` für einen detached Run.
:::


- **Beispiele**:

Beispiel: Auf einen Run warten und die Ausgabe ausgeben

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

Szenario: anyrun-Runs auflisten, um eine Run ID zu finden

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Verwendung**:

```sh
x gh anyrun wait <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Run ID (wird von `x gh anyrun run` ausgegeben oder über `x gh action run ll` ermittelt) |

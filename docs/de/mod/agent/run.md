---
url: /de/mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[Abkürzungsalias] Äquivalent zu `x agent job run`, führt Aufgaben mit vordefinierter Agent-Konfiguration aus


::: tip
Abkürzungsalias: `x agent run` ist eine Abkürzung für `x agent job run`, vollständig äquivalent
:::

::: tip Unterschied zwischen run und exec:
- run: Erfordert agent.md-Konfiguration, geeignet für standardisierte, wiederverwendbare Workflows


- exec: Direkte Beschreibung, geeignet für einmalige, explorative Aufgaben



run unterstützt alle exec-Parameter (--harness, --max-iterations usw.)
:::

::: tip Beispiel für das agent.md-Format:
```

# Role

You are a senior frontend developer.


# Rules

- Use TypeScript

- Follow React best practices

```



Unterstützte Dateien: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip Häufige Parameterkombinationen:
--yolo: Gefährliche Operationen automatisch bestätigen (z. B. Dateien löschen)



--skill: Zusätzliche Skills laden, z. B. `x agent run --skill python --skill docker ./agent.md "deploy"`



--goal: Aufgabenziel aus der Konfigurationsdatei überschreiben



--prompt: Systemprompt anhängen
:::


## Beispiele

Beispiel: Standardisierte Aufgabe mit agent.md-Konfiguration ausführen

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

Beispiel: Auto-Deployment im Yolo-Modus (gefährliche Operationen ohne Bestätigung)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

Beispiel: Angabe von job-id + Skills, Status später leicht nachverfolgbar

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

Beispiel: Iterationen begrenzen + Debug-Modus, Probleme schnell lokalisieren

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

Beispiel: Bestimmter Harness + kontinuierliche Session für lange Aufgaben

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## Verwendung

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der agent-Konfigurationsdatei oder des Verzeichnisses |
| `#n` | Zusätzliche Argumente/Beschreibungstext |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--skill` |  | Zusätzliche Skills laden (mehrfach verwendbar) |
| `--job-dir` |  | Übergeordneter Pfad für Aufgabenprotokollverzeichnisse |
| `--job-id` |  | Aufgaben-ID (standardmäßig automatisch als Zeitstempel erzeugt, z. B. 260527_193035) |
| `--goal` |  | Aufgabenzielbeschreibung überschreiben |
| `--prompt` |  | Systemprompt anhängen |
| `--exp` |  | Historische Erfahrungen und Lektionen injizieren (beeinflusst KI-Entscheidungen) |
| `--harness` |  | KI-Tool-Schnittstelle angeben |
| `--max-iterations` |  | Maximale Iterationsanzahl (verhindert Endlosschleifen, Standard 100) |
| `--inrow` |  | Schwellenwert zum Stoppen bei aufeinanderfolgendem Fortschrittsmangel (Standard 2) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--continuous` | Kontinuierlicher Sitzungsmodus (alle Iterationen teilen eine Session, vollständiger Kontext bleibt erhalten) |
| `--debug` | Debug-Protokolle ausgeben, interne Anfragen jeder Iteration anzeigen |

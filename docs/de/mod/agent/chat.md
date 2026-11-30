---
url: /de/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

Interaktiven KI-Chat starten mit Sitzungswiederverwendung und Workspace-Bindung


::: tip chat ist ein interaktiver Gesprächsmodus, der die native Oberfläche des KI-Tools startet
Ideal für Szenarien mit mehreren Gesprächsrunden, schrittweiser Klärung und Echtzeit-Exploration
:::

::: tip
--workspace bindet ein Arbeitsverzeichnis; die KI startet darin und liest AGENTS.md

--reference-workspace referenziert einen externen Workspace als schreibgeschützten Kontext
:::


## Beispiele

Beispiel: Interaktiven KI-Chat starten

```sh
x agent chat
```

Beispiel: Chat in einem Workspace starten

```sh
x agent chat --workspace ./myproject
```

Beispiel: Denkmodus deaktivieren, um Tokens zu sparen

```sh
x agent chat --no-thinking
```

## Verwendung

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Optionaler Inhalt des initialen Prompts, gesendet vor dem Wechsel in die interaktive Oberfläche |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--harness` |  | KI-Tool angeben (überschreibt die Standardkonfiguration) |
| `-f`, `--file` |  | Datei an den initialen Prompt anhängen (mehrfach verwendbar) |
| `--workspace` |  | Arbeitsverzeichnis binden; die KI startet darin und liest den Kontext |
| `--reference-workspace` |  | Externen Workspace als schreibgeschützten Kontext referenzieren |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--pipe` | Inhalt von stdin/Pipe lesen und an den initialen Prompt anhängen |
| `--no-thinking` | Den KI-Denkprozess überspringen und das Ergebnis direkt ausgeben (spart Tokens) |

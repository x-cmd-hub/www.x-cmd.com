---
url: /de/mod/slash/run.md
---
# x slash run

Den angegebenen Slash-Command über x agent request ausführen

## Beispiele

Beispiel: review mit einer Beschreibung ausführen

```sh
x slash run review "Check the changes in this PR"
```

Beispiel: direkt mit einer beschreibenden Aussage ausführen

```sh
/review "Check the changes in this PR"
```

Beispiel: Metadaten von review anzeigen

```sh
/review --info
```

Beispiel: vollständigen Inhalt von review anzeigen

```sh
/review --cat
```

## Verwendung

```sh
x slash run [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Slash-Commands |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--info` | Metadaten des Slash-Commands anzeigen, ohne ihn auszuführen |
| `--cat` | Vollständigen Inhalt des Slash-Commands anzeigen, ohne ihn auszuführen |
| `--debug` | Debug-Modus aktivieren, JSON-Parsing und Ereignisprotokolle in Echtzeit ausgeben |
| `--quick` | So schnell wie möglich, den Denkprozess reduzieren |

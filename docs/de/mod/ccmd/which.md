---
url: /de/mod/ccmd/which.md
---
# x ccmd which

Cache-Dateipfad für den angegebenen Befehl anzeigen

## Beispiele

Beispiel: Cache-Pfad für den Befehl curl anzeigen

```sh
x ccmd which curl
```

Beispiel: Cache-Pfad für einen Befehl mit Argumenten anzeigen

```sh
x ccmd which "curl https://api.example.com"
```

## Verwendung

```sh
x ccmd which <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Befehl und Argumente, für die der Cache-Pfad abgefragt werden soll |

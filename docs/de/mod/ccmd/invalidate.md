---
url: /de/mod/ccmd/invalidate.md
---
# x ccmd invalidate

Cache des angegebenen Befehls invalidieren, wird beim nächsten Lauf neu erzeugt

## Beispiele

Beispiel: Cache für den Befehl curl löschen

```sh
x ccmd invalidate curl
```

Beispiel: Cache für einen bestimmten Befehl mit Argumenten löschen

```sh
x ccmd invalidate "curl https://api.example.com"
```

## Verwendung

```sh
x ccmd invalidate|- <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Befehl und Argumente, deren Cache invalidiert werden soll |

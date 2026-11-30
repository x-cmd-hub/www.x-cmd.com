---
url: /de/mod/hash/match.md
---
# x hash match

Dateihash still gegen den erwarteten Wert vergleichen (für Skripte). Gibt 0 bei Übereinstimmung, 1 bei Abweichung und 2 bei unbekanntem Algorithmus zurück. Ohne Ausgabe.

## Verwendung

```sh
x hash match <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dateipfad |
| `#2` | Erwarteter Hash-Wert (32/64/128 Zeichen für MD5/SHA256/SHA512) |

---
url: /de/mod/hash/assert.md
---
# x hash assert

Dateihash gegen den erwarteten Wert prüfen (Algorithmus wird anhand der Länge automatisch erkannt). Übereinstimmung/Abweichung wird über die Protokollausgabe angezeigt. Gibt 0 bei Übereinstimmung und 1 bei Abweichung zurück. "verify" ist ein Alias für "assert".

## Verwendung

```sh
x hash assert|verify <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dateipfad |
| `#2` | Erwarteter Hash-Wert (32/64/128 Zeichen für MD5/SHA256/SHA512) |

---
url: /de/mod/mac/airdrop.md
---
# x mac airdrop

AirDrop verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac airdrop status](#x-mac-airdrop-status) | Aktuellen AirDrop-Sichtbarkeitsstatus prüfen |
| [x mac airdrop set](#x-mac-airdrop-set) | AirDrop-Sichtbarkeitsmodus festlegen |


### x mac airdrop status

Aktuellen AirDrop-Sichtbarkeitsstatus prüfen


- **Verwendung**:

```sh
x mac airdrop status
```

### x mac airdrop set

AirDrop-Sichtbarkeitsmodus festlegen


- **Beispiele**:

Aktuellen AirDrop-Sichtbarkeitsstatus prüfen

```sh
x mac airdrop status
```

AirDrop so einstellen, dass es nur für Kontakte sichtbar ist

```sh
x mac airdrop set contacts
```

- **Verwendung**:

```sh
x mac airdrop set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Sichtbarkeitsmodus<br>`everyone` &#124; `contacts` &#124; `off` |

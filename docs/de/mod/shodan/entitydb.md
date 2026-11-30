---
url: /de/mod/shodan/entitydb.md
---
# x shodan entitydb

Informationen zu US-börsennotierten Unternehmen abfragen

## Beispiele

Gelistete US-Unternehmen

```sh
x shodan entitydb ls
```

Sucht im Netzwerkdatenbank nach Informationen über GOOGL Inc.

```sh
x shodan entitydb search GOOGL
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | Gelistete US-Unternehmen |
| [x shodan entitydb search](#x-shodan-entitydb-search) | US-Unternehmen suchen |


### x shodan entitydb ls

Gelistete US-Unternehmen


- **Verwendung**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

US-Unternehmen suchen


- **Verwendung**:

```sh
x shodan entitydb search <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Gibt den Namen eines Unternehmens oder eine ID an |

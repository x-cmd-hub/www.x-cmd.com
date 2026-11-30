---
url: /de/mod/env/depend.md
---
# x env depend

Paketabhängigkeiten prüfen

## Beispiele

Finde heraus, welche installierten Pakete von node abhängen

```sh
x env depend dependency node
```

Abhängigkeiten des Pakets ts-node finden

```sh
x env depend dependent ts-node
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | Abhängigkeiten eines angegebenen Pakets finden |
| [x env depend dependency](#x-env-depend-dependency) | Finde installierte Pakete, die von einer bestimmten Software abhängen |


### x env depend dependent

Abhängigkeiten eines angegebenen Pakets finden


- **Verwendung**:

```sh
x env depend dependent
```

### x env depend dependency

Finde installierte Pakete, die von einer bestimmten Software abhängen


- **Verwendung**:

```sh
x env depend dependency
```
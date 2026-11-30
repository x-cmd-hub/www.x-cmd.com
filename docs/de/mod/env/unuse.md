---
url: /de/mod/env/unuse.md
---
# x env unuse

Das angegebene Paket aus der Benutzerumgebung entfernen. Unterstützt von `x pkg unuse`.

## Beispiele

Die von `use` verwendeten Pakete bun und go abbrechen

```sh
x env unuse bun go
```

## Verwendung

```sh
x env unuse [OPTIONS] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | pkg-Anwendung und ihre Version, Format: &lt;Paketname&gt;=&lt;Versionsnummer&gt; |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |

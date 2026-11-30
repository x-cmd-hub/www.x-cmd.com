---
url: /de/mod/pkg/unuse.md
---
# x pkg unuse

Die Umgebung entfernen, in der das angegebene Paket per use link verknüpft ist

## Beispiele

bun und go aus dem try in der Sitzung der aktuellen Shell abbrechen

```sh
x pkg unuse bun go
```

## Verwendung

```sh
x pkg unuse [OPTIONS] <#n>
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

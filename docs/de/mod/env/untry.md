---
url: /de/mod/env/untry.md
---
# x env untry

Das angegebene Paket aus der aktuellen Shell-Sitzung entfernen. Unterstützt von `x pkg untry`.

## Beispiele

bun und go von `try` in der aktuellen Shell-Sitzung abbrechen

```sh
x env untry bun go
```

## Verwendung

```sh
x env untry [OPTIONS] <#n>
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

---
url: /de/mod/env/try.md
---
# x env try

Das angegebene Paket in der aktuellen Shell-Sitzung temporär verwenden. Unterstützt von `x pkg try`.

## Beispiele

Die Standardversion von jq in der aktuellen Shell-Sitzung verwenden

```sh
x env try jq
```

Die Standardversion von bun und die Version 1.17.13 von go in der aktuellen Shell-Sitzung verwenden

```sh
x env try bun go=1.17.13
```

## Verwendung

```sh
x env try [OPTIONS] <#n>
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

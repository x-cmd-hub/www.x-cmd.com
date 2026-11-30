---
url: /de/mod/pkg/use.md
---
# x pkg use

Das angegebene Paket für die globale Umgebung festlegen

## Beispiele

Node zur Verwendung in der globalen Umgebung einrichten

```sh
x pkg use node
```

Die globale Umgebung für die Version 1.17.13 von go, die Version pypy3.9-v7.3.9 von python und die Version v18.12.0 von node einrichten

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## Verwendung

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Paket und seine Version, Format: &lt;Paketname&gt;[=&lt;Version&gt;] |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkg use --upgrade](#x-pkg-use-upgrade) | Aktualisiert die Version des angegebenen Pakets in der globalen Umgebung, standardmäßig auf die Version 'default' |


### x pkg use --upgrade

Aktualisiert die Version des angegebenen Pakets in der globalen Umgebung, standardmäßig auf die Version 'default'


- **Beispiele**:

Alle im globalen Umfeld verwendeten Pakete auf die Standardversion aktualisieren

```sh
x pkg use --upgrade --all
```

Die im globalen Umfeld verwendeten Pakete jq, yq und fzf auf die Standardversion aktualisieren

```sh
x pkg use --upgrade jq yq fzf
```

- **Verwendung**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Paket und seine Version, Format: &lt;Paketname&gt;[=&lt;Version_zu_Aktualisieren&gt;] |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | Aktualisiert die Versionen aller Pakete in der globalen Umgebung |


### x pkg use --upgrade --all

Aktualisiert die Versionen aller Pakete in der globalen Umgebung


- **Verwendung**:

```sh
x pkg use --upgrade --all
```
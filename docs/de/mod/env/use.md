---
url: /de/mod/env/use.md
---
# x env use

Das angegebene Paket zur Benutzerumgebung hinzufügen. Unterstützt von `x pkg use`.

## Beispiele

node in der Benutzerumgebung einrichten

```sh
x env use node
```

Die Benutzerumgebung auf go-Version 1.17.13, python-Version pypy3.9-v7.3.9 und node-Version v18.12.0 einstellen

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

Alle in der Benutzerumgebung verwendeten Pakete auf die Standardversion aktualisieren

```sh
x env use --upgrade --all
```

Die in der Benutzerumgebung verwendeten Pakete jq, yq und fzf auf die Standardversion aktualisieren

```sh
x env use --upgrade jq yq fzf
```

## Verwendung

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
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
| [x env use --upgrade](#x-env-use-upgrade) | Aktualisiert die Version des angegebenen Pakets in der globalen Umgebung, standardmäßig auf die Version 'default' |


### x env use --upgrade

Aktualisiert die Version des angegebenen Pakets in der globalen Umgebung, standardmäßig auf die Version 'default'


- **Beispiele**:

Alle in der Benutzerumgebung verwendeten Pakete auf die Standardversion aktualisieren

```sh
x env use --upgrade --all
```

Die in der Benutzerumgebung verwendeten Pakete jq, yq und fzf auf die Standardversion aktualisieren

```sh
x env use --upgrade jq yq fzf
```

- **Verwendung**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x env use --upgrade --all](#x-env-use-upgrade-all) | Aktualisiert die Versionen aller Pakete in der globalen Umgebung |


### x env use --upgrade --all

Aktualisiert die Versionen aller Pakete in der globalen Umgebung


- **Verwendung**:

```sh
x env use --upgrade --all
```
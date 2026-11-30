---
url: /de/mod/cd/--relm.md
---
# x cd --relm

relm-Verwaltung


::: tip Der relm-Name [ws&#124;git&#124;nm&#124;lm] ist bereits vergeben.
:ws   verweist auf das aktuelle Wurzelverzeichnis des .x-cmd-Arbeitsbereichs

  :git  verweist auf das aktuelle .git-Verzeichnis

  :nm   verweist auf das aktuelle .node_modules-Verzeichnis

  :lm   verweist auf das aktuelle .lua_modules-Verzeichnis
:::


## Beispiele

Alle in der Umgebung definierten relm-Werte auflisten

```sh
c -r ls
```

Das relm-Verzeichnis mit dem Namen git abrufen

```sh
c -r get git
```

Alias für benutzerdefinierte Pfade festlegen und in das entsprechende Verzeichnis wechseln

```sh
c -r set t /path/to/directory
c :t

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | Vordefinierte und benutzerdefinierte relms auflisten |
| [x cd --relm set](#x-cd-relm-set) | Ein benutzerdefiniertes relm-Verzeichnis festlegen |
| [x cd --relm get](#x-cd-relm-get) | Das angegebene relm-Verzeichnis abrufen |
| [x cd --relm rm](#x-cd-relm-rm) | Das angegebene relm-Verzeichnis löschen |
| [x cd --relm cd](#x-cd-relm-cd) | Zum angegebenen relm-Verzeichnis wechseln |


### x cd --relm ls

Vordefinierte und benutzerdefinierte relms auflisten


- **Verwendung**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

Ein benutzerdefiniertes relm-Verzeichnis festlegen


- **Verwendung**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Relm-Name |
| `#2` | Verzeichnispfad |


### x cd --relm get

Das angegebene relm-Verzeichnis abrufen


- **Verwendung**:

```sh
x cd --relm|-r get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Relm-Name |


### x cd --relm rm

Das angegebene relm-Verzeichnis löschen


- **Verwendung**:

```sh
x cd --relm|-r rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Relm-Name |


### x cd --relm cd

Zum angegebenen relm-Verzeichnis wechseln


- **Verwendung**:

```sh
x cd --relm|-r cd <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Relm-Name |

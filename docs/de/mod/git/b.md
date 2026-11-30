---
url: /de/mod/git/b.md
---
# x git b

Verbesserter Branch-Manager

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | Branches auflisten |
| [x git b mv](#x-git-b-mv) | Branch umbenennen |
| [x git b cp](#x-git-b-cp) | Branch kopieren |
| [x git b rm](#x-git-b-rm) | Branch entfernen |
| [x git b desc](#x-git-b-desc) | Branch-Beschreibung anzeigen |
| [x git b map](#x-git-b-map) | Sammelbranch-Aktion auswählen |


### x git b ls

Branches auflisten


- **Verwendung**:

```sh
x git b|branch ls
```

### x git b mv

Branch umbenennen


- **Verwendung**:

```sh
x git b|branch mv <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | alter Branchname |
| `#2` | neuer Branchname |


### x git b cp

Branch kopieren


- **Verwendung**:

```sh
x git b|branch cp <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Basis-Branch |
| `#2` | neuer Branchname |


### x git b rm

Branch entfernen


- **Verwendung**:

```sh
x git b|branch rm <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Branchname |


### x git b desc

Branch-Beschreibung anzeigen


- **Verwendung**:

```sh
x git b|branch desc <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` |  |


### x git b map

Sammelbranch-Aktion auswählen


- **Verwendung**:

```sh
x git b|branch map <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Remote-Name |
| `#2` | Aktionscode |

---
url: /de/mod/git/sy.md
---
# x git sy

git-Synchronisationsaktion

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | Tracking synchronisieren und Remote-Branch verbinden |
| [x git sy pull](#x-git-sy-pull) | Remote synchronisiert pullen |
| [x git sy push](#x-git-sy-push) | Remote synchronisiert pushen |
| [x git sy run](#x-git-sy-run) | Remote-Repository synchronisieren |


### x git sy track

Tracking synchronisieren und Remote-Branch verbinden


- **Verwendung**:

```sh
x git sy|sync track <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | lokaler Branch |
| `#2` | Remote-Branch |


### x git sy pull

Remote synchronisiert pullen


- **Verwendung**:

```sh
x git sy|sync pull <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Remote-Name |


### x git sy push

Remote synchronisiert pushen


- **Verwendung**:

```sh
x git sy|sync push <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Remote-Name oder URL |


### x git sy run

Remote-Repository synchronisieren


- **Verwendung**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Remote-Name oder URL |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--clean`, `-c` | Nicht committete Änderungen bei Bedarf in den stash legen |

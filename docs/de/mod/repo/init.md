---
url: /de/mod/repo/init.md
---
# x repo init

Ein bare-Repo von uninitialisiert auf initialisiert bringen: das bare-Repo bei Bedarf anlegen (fernklonen, wenn erreichbar, sonst lokal anlegen), eine minimale README erzeugen, committen, nach main pushen und dann den Standard-Worktree anhängen

## Verwendung

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h` | Hilfe zu init anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | Repo-id (z. B. x-bash/repo); das bare-Repo wird bei Bedarf angelegt, wenn es fehlt |


### x repo init id

Repo-id (z. B. x-bash/repo); das bare-Repo wird bei Bedarf angelegt, wenn es fehlt


- **Verwendung**:

```sh
x repo init id
```
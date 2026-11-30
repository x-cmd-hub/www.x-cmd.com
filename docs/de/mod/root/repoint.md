---
url: /de/mod/root/repoint.md
---
# x root repoint

Verwalten, wohin das x-cmd-Wurzelverzeichnis (`___X_CMD_ROOT`) tatsächlich zeigt — den Instanzordner des Wurzelverzeichnisses an einen anderen Ort verschieben und am ursprünglichen Ort einen symbolischen Link hinterlassen

## Beispiele

Den tatsächlichen Pfad anzeigen, auf den das x-cmd-Wurzelverzeichnis zeigt

```sh
x root repoint
```

Den Instanzordner des Wurzelverzeichnisses nach ~/disk2/x-cmd-root verschieben; der ursprüngliche ___X_CMD_ROOT-Pfad bleibt als symbolischer Link darauf

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Den Repoint rückgängig machen und den Instanzordner des Wurzelverzeichnisses zurück auf den Standardpfad verschieben

```sh
x root repoint revoke
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | Den tatsächlichen Pfad anzeigen, auf den das x-cmd-Wurzelverzeichnis zeigt (der echte Pfad nach dem Auflösen symbolischer Links) |
| [x root repoint apply](#x-root-repoint-apply) | Den Instanzordner des x-cmd-Wurzelverzeichnisses auf den Zielpfad verschieben und `___X_CMD_ROOT` über einen symbolischen Link darauf zeigen lassen (der Zielpfad darf nicht existieren) |
| [x root repoint revoke](#x-root-repoint-revoke) | Repoint rückgängig machen — den Instanzordner des Wurzelverzeichnisses auf den `___X_CMD_ROOT`-Standardpfad zurückverschieben und den symbolischen Link entfernen |


### x root repoint current

Den tatsächlichen Pfad anzeigen, auf den das x-cmd-Wurzelverzeichnis zeigt (der echte Pfad nach dem Auflösen symbolischer Links)


- **Verwendung**:

```sh
x root repoint current
```

### x root repoint apply

Den Instanzordner des x-cmd-Wurzelverzeichnisses auf den Zielpfad verschieben und `___X_CMD_ROOT` über einen symbolischen Link darauf zeigen lassen (der Zielpfad darf nicht existieren)


- **Beispiele**:

Pfad zum Zielordner (darf nicht existieren; wird beim Verschieben automatisch erstellt)

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Verwendung**:

```sh
x root repoint apply <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Den Instanzordner des Wurzelverzeichnisses nach ~/disk2/x-cmd-root verschieben; `___X_CMD_ROOT` wird zu einem symbolischen Link darauf |


### x root repoint revoke

Repoint rückgängig machen — den Instanzordner des Wurzelverzeichnisses auf den `___X_CMD_ROOT`-Standardpfad zurückverschieben und den symbolischen Link entfernen


- **Beispiele**:

Zurück auf den Standardpfad verschieben und `___X_CMD_ROOT` wieder zu einem echten Ordner machen

```sh
x root repoint revoke
```

- **Verwendung**:

```sh
x root repoint revoke
```
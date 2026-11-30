---
url: /de/mod/env/var.md
---
# x env var

Umgebung sichern oder wiederherstellen

## Beispiele

Die Umgebungsvariable HELLO aus der Sicherung wiederherstellen

```sh
x env var recover HELLO
```

Die von allen Variablen aufgezeichnete Umgebung wiederherstellen

```sh
x env var recoverall
```

Den PATH des aktuellen node und java in den Variablen np und jp speichern; Die node-Umgebung sichern

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

Die in den Variablen np und jp aufgezeichnete Umgebung wiederherstellen

```sh
x env var recover np jp
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | Umgebungsvariablen sichern |
| [x env var get_backup](#x-env-var-get-backup) | Anzeige der Werte gesicherter Umgebungsvariablen |


### x env var backup

Umgebungsvariablen sichern


- **Verwendung**:

```sh
x env var backup
```

### x env var get_backup

Anzeige der Werte gesicherter Umgebungsvariablen


- **Verwendung**:

```sh
x env var get_backup
```
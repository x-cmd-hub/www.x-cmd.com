---
url: /de/mod/root.md
---
# x root

x-cmd-Wurzelverzeichnisverwaltung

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

Alle wichtigen x-cmd-Variablen und ihre entsprechenden Verzeichnispfade auflisten

```sh
x root
```

Dotconfig-Link aktivieren und die Konfiguration nach ~/.config/x-cmd-cfg verschieben

```sh
x root dotconfig activate
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x root ls](/de/mod/root/ls.md) | Alle wichtigen x-cmd-Variablen und ihre entsprechenden Verzeichnispfade auflisten |
| [x root repoint](/de/mod/root/repoint.md) | Verwalten, wohin das x-cmd-Wurzelverzeichnis (`___X_CMD_ROOT`) tatsächlich zeigt — den Instanzordner des Wurzelverzeichnisses an einen anderen Ort verschieben und am ursprünglichen Ort einen symbolischen Link hinterlassen |
| [x root dotconfig](/de/mod/root/dotconfig.md) | x-cmd-Modulkonfiguration nach ~/.config abbilden, um die globale Synchronisierung mit Tools wie chezmoi zu erleichtern |

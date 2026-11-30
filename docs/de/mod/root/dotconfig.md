---
url: /de/mod/root/dotconfig.md
---
# x root dotconfig

x-cmd-Modulkonfiguration nach ~/.config abbilden, um die globale Synchronisierung mit Tools wie chezmoi zu erleichtern

## Beispiele

Dotconfig-Link aktivieren und die Konfiguration nach ~/.config/x-cmd-cfg verschieben

```sh
x root dotconfig activate
```

Den aktuellen Status des Dotconfig-Links anzeigen

```sh
x root dotconfig status
```

Prüfen, ob dotconfig aktiviert ist

```sh
x root dotconfig isactivated
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | Dotconfig-Link aktivieren: Konfigurationsverzeichnis nach ~/.config/x-cmd-cfg verschieben und symbolischen Link erstellen |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | Prüfen, ob der Dotconfig-Link aktiviert ist |
| [x root dotconfig status](#x-root-dotconfig-status) | Den aktuellen Status des Dotconfig-Links anzeigen |


### x root dotconfig activate

Dotconfig-Link aktivieren: Konfigurationsverzeichnis nach ~/.config/x-cmd-cfg verschieben und symbolischen Link erstellen


- **Verwendung**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

Prüfen, ob der Dotconfig-Link aktiviert ist


- **Verwendung**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

Den aktuellen Status des Dotconfig-Links anzeigen


- **Verwendung**:

```sh
x root dotconfig status
```
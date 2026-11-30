---
url: /de/mod/mac.md
---
# x mac

Das Mac-Modul ist eine Sammlung praktischer Werkzeuge, die speziell für macOS-Benutzer entwickelt wurden. Ziel ist es, die Automatisierung von Aufgaben mit Skripten oder die Fernverwaltung des Mac zu erleichtern.

## Beispiele

Fingerabdruck (touchid) zur sudo-Verifizierung verwenden und bei Fehlschlag zur Passwortverifizierung zurückkehren

```sh
x mac tidsudo enable
```

claudecode öffnen, Zugriff verweigern auf: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

Die Alias-Funktion aktivieren; ohne Parameter wird standardmäßig m verwendet, und künftig kann m anstelle von x mac verwendet werden

```sh
x mac alias enable
```

Systeminformationen anzeigen

```sh
x mac info
```

Batterieinformationen abrufen

```sh
x mac b
```

Die Ausgabelautstärke auf 24 % einstellen

```sh
x mac vol set 24
```

Netzwerkqualität testen

```sh
x mac net test
```

Desktop-Sperrbildschirm

```sh
x mac lock
```

In den Ruhezustand wechseln

```sh
x mac sleep
```

Warnungen ignorieren, der Computer wurde erzwungen heruntergefahren

```sh
x mac shutdown -y
```

Papierkorb leeren

```sh
x mac trash empty
```

Die Liste der Festplatten anzeigen

```sh
x mac disk ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac info](/de/mod/mac/info.md) | Systeminformationen anzeigen |
| [x mac mem](/de/mod/mac/mem.md) | Speichernutzung des Systems anzeigen (basierend auf vm_stat) |
| [x mac battery](/de/mod/mac/battery.md) | Batterieinformationen abrufen |
| [x mac alias](/de/mod/mac/alias.md) | Einen Alias für den Befehl `x mac` festlegen |
| [x mac note](/de/mod/mac/note.md) | Kommandozeilen-Schnittstelle für Apple Notes |
| [x mac re](/de/mod/mac/re.md) | Eine Kommandozeilenschnittstelle zum Verwalten von Apple-Erinnerungen |
| [x mac lock](/de/mod/mac/lock.md) | Sperrbildschirm des Desktops |
| [x mac screensave](/de/mod/mac/screensave.md) | Bildschirmschoner aktivieren |
| [x mac sleep](/de/mod/mac/sleep.md) | Ruhezustand wird aktiviert |
| [x mac restart](/de/mod/mac/restart.md) | Neustart des Systems |
| [x mac logout](/de/mod/mac/logout.md) | Aktuellen Benutzer abmelden |
| [x mac shutdown](/de/mod/mac/shutdown.md) | System wird heruntergefahren |
| [x mac sysctl](/de/mod/mac/sysctl.md) | Schneller interaktiver Zugriff auf sysctl-Daten |
| [x mac vol](/de/mod/mac/vol.md) | Ausgabelautstärke verwalten |
| [x mac disk](/de/mod/mac/disk.md) | Datenträgerverwaltung |
| [x mac bluetooth](/de/mod/mac/bluetooth.md) | Bluetooth-Verwaltung |
| [x mac proxy](/de/mod/mac/proxy.md) | Wi-Fi-Netzwerk-Proxy-Einstellungen verwalten. Kurzform für 'x mac wifi proxy'. |
| [x mac wifi](/de/mod/mac/wifi.md) | Wi-Fi-Verwaltung |
| [x mac net](/de/mod/mac/net.md) | Netzwerkverwaltung |
| [x mac sshd](/de/mod/mac/sshd.md) | Den OpenSSH-Server verwalten |
| [x mac fw](/de/mod/mac/fw.md) | Die Firewall verwalten |
| [x mac ntp](/de/mod/mac/ntp.md) | Einstellungen des Network Time Protocol (NTP) verwalten |
| [x mac airdrop](/de/mod/mac/airdrop.md) | AirDrop verwalten |
| [x mac vpn](/de/mod/mac/vpn.md) | VPN-Verbindungen verwalten |
| [x mac dock](/de/mod/mac/dock.md) | Dock verwalten |
| [x mac wallpaper](/de/mod/mac/wallpaper.md) | Schreibtisch-Hintergrund verwalten |
| [x mac launchpad](/de/mod/mac/launchpad.md) | Launchpad-Oberfläche verwalten |
| [x mac appid](/de/mod/mac/appid.md) | Alle im Verzeichnis /Applications installierten Apps mit ihrer App-ID auflisten |
| [x mac trash](/de/mod/mac/trash.md) | Papierkorb verwalten |
| [x mac as](/de/mod/mac/as.md) | Mac App Store verwalten |
| [x mac tidsudo](/de/mod/mac/tidsudo.md) | TouchID-Unterstützung für die sudo-Authentifizierung verwalten |
| [x mac systemsetup](/de/mod/mac/systemsetup.md) | Systemeinstellungen |
| [x mac name](/de/mod/mac/name.md) | Gerätenamen verwalten |
| [x mac lang](/de/mod/mac/lang.md) | Einstellungen der Systemsprache verwalten |
| [x mac sandbox](/de/mod/mac/sandbox.md) | Sandbox, ein Wrapper für das macOS-sandbox-exec; Benutzer können jetzt mit `-0|-1|-3|-5|-9` grundlegende Berechtigungen setzen sowie Berechtigungen hinzufügen/entfernen. |

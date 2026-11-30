---
url: /de/mod/service.md
---
# x service

Systemdienste verwalten, einschliesslich Start, Stopp, Neustart und Statusabfrage.

Unterstuetzt die Anzeige von Dienstprotokollen, die Pruefung des Alive-Status sowie Pausieren/Fortsetzen von Diensten.


::: tip Der Dienstname kann mit oder ohne .service-Endung angegeben werden.
Mit dem Unterbefehl log koennen Sie die Echtzeit-Ausgabe des Dienstprotokolls ansehen.
:::


## Beispiele

Beispiel: nginx-Dienst starten

```sh
x service start nginx
```

Beispiel: nginx-Dienst stoppen

```sh
x service stop nginx
```

Beispiel: nginx-Dienst neu starten

```sh
x service restart nginx
```

Beispiel: Status des nginx-Dienstes abfragen

```sh
x service status nginx
```

Beispiel: nginx-Dienstprotokoll ansehen

```sh
x service log nginx
```

Beispiel: pruefen, ob der nginx-Dienst aktiv ist

```sh
x service isalive nginx
```

Beispiel: nginx-Dienst pausieren

```sh
x service pause nginx
```

Beispiel: nginx-Dienst fortsetzen

```sh
x service resume nginx
```

Beispiel: myservice fuer den Autostart registrieren

```sh
x service install myservice
```

Beispiel: myservice aus dem Autostart entfernen

```sh
x service uninstall myservice
```

## Verwendung

```sh
x service [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dienstname |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x service start](/de/mod/service/start.md) | Den angegebenen Dienst starten |
| [x service stop](/de/mod/service/stop.md) | Den angegebenen Dienst stoppen |
| [x service restart](/de/mod/service/restart.md) | Den angegebenen Dienst neu starten |
| [x service status](/de/mod/service/status.md) | Dienststatus anzeigen |
| [x service log](/de/mod/service/log.md) | Dienstprotokoll anzeigen |
| [x service isalive](/de/mod/service/isalive.md) | Pruefen, ob der Dienst aktiv ist |
| [x service pause](/de/mod/service/pause.md) | Dienst pausieren |
| [x service resume](/de/mod/service/resume.md) | Den pausierten Dienst fortsetzen |
| [x service rm](/de/mod/service/rm.md) | Dienst entfernen |
| [x service install](/de/mod/service/install.md) | Dienst fuer den Autostart registrieren (erzeugt launchd-plist oder systemd-Unit) |
| [x service uninstall](/de/mod/service/uninstall.md) | Dienst aus dem Autostart entfernen |

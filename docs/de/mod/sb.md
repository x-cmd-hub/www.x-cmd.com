---
url: /de/mod/sb.md
---
# x sb

`x sb` ist ein plattformübergreifender Sandbox-Runner, der Befehle mit minimalen Berechtigungen ausführt.

Er unterstützt eine Deno-artige Rechteverwaltung, etwa `--net` für Netzwerkzugriff, `--tty` für TTY-Zugriff und `--pwd` für den Zugriff auf das aktuelle Verzeichnis.



Unter macOS verwendet er `sandbox-exec` mit dynamisch erzeugten Profilen;

unter Linux nutzt er pledge-artige Einschränkungen;

auf nicht unterstützten Systemen kann die Ausführung mit `___X_CMD_SB_RUN_ANYWAY=1` erzwungen werden.



Ideal, um Skripte oder Werkzeuge in leichtgewichtigen, rechtebeschränkten Umgebungen abzusichern, ohne vollständige Container zu benötigen.

## Beispiele

curl-Zugriff blockieren

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Schreibzugriff auf das Verzeichnis "./tmp" erlauben. Der Befehl `touch /tmp/test.txt` sollte erfolgreich sein

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

Auf das Benutzerverzeichnis zugreifen. Der Befehl `ls ~` sollte erfolgreich sein

```sh
x sb --home ls ~
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x sb airrun](/de/mod/sb/airrun.md) | Bietet breiten Zugriff auf lokale Ressourcen (z. B. Dateisystem, TTY) und verbietet gleichzeitig den Netzwerkzugriff |
| [x sb editrun](/de/mod/sb/editrun.md) | Ermöglicht Vorgänge zum Ändern angegebener Verzeichnisse oder Dateien (z. B. Erstellen, Schreiben oder Löschen von Dateien) |
| [x sb stdiorun](/de/mod/sb/stdiorun.md) | Stellt eine stark eingeschränkte Sandbox-Umgebung bereit und verbietet Dateisystemänderungen sowie Netzwerkzugriff |

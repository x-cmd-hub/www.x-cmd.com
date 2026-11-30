---
url: /de/mod/ccmd.md
---
# x ccmd

Cache die Ergebnisse von Befehlsausführungen, um zeitaufwändige Befehle nicht erneut

auszuführen.

Unterstützt eine Ablaufzeit für den Cache (Format n[smhdw]) sowie automatische

Invalidierung und Aktualisierung.

Ideal zum Cachen langsamer Vorgänge wie curl oder komplexer Abfragen.


::: tip **Standardausführung**: `x ccmd -- <command>` cached direkt die Befehlsausgabe
**Zeiteinheiten**: s(Sekunde), m(Minute), h(Stunde), d(Tag), w(Woche) - Standard 1d

**Beispiel**: `x ccmd 1h -- curl https://api.example.com/data`



**Hinweis**: Beim Unterbefehl exec ist der Trenner -- erforderlich, um die ccmd-Argumente

vom auszuführenden Befehl zu trennen
:::


## Beispiele

Beispiel: Ergebnis des Befehls ls zwischenspeichern (Standard 1 Tag)

```sh
x ccmd -- ls -la
```

Beispiel: HTTP-Anfrage für 1 Stunde zwischenspeichern

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

Beispiel: IP-Geolokalisierungsabfrage für 30 Minuten zwischenspeichern

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

Beispiel: Cache-Pfad für den Befehl curl anzeigen

```sh
x ccmd which curl
```

Beispiel: Cache für den Befehl curl löschen

```sh
x ccmd invalidate curl
```

Beispiel: alle Caches löschen

```sh
x ccmd clear
```

Beispiel: benutzerdefiniertes Cache-Verzeichnis verwenden

```sh
x ccmd setup /tmp/my-cache
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ccmd which](/de/mod/ccmd/which.md) | Cache-Dateipfad für den angegebenen Befehl anzeigen |
| [x ccmd clear](/de/mod/ccmd/clear.md) | Alle Cache-Dateien löschen |
| [x ccmd invalidate](/de/mod/ccmd/invalidate.md) | Cache des angegebenen Befehls invalidieren, wird beim nächsten Lauf neu erzeugt |
| [x ccmd setup](/de/mod/ccmd/setup.md) | Benutzerdefiniertes Cache-Verzeichnis festlegen (Standard ist das temporäre Systemverzeichnis) |
| [x ccmd teardown](/de/mod/ccmd/teardown.md) | Benutzerdefinierte Cache-Verzeichniseinstellung bereinigen und entfernen |
| [x ccmd exec](/de/mod/ccmd/exec.md) | Befehl ausführen und Ergebnis zwischenspeichern (Standard-Unterbefehl) |
| [x ccmd v1](/de/mod/ccmd/v1.md) | v1-API-Schnittstelle (interne Nutzung) |
| [x ccmd _x_cmd_advise_json](/de/mod/ccmd/_x_cmd_advise_json.md) | advise-JSON erzeugen (interne Nutzung) |

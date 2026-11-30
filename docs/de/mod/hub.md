---
url: /de/mod/hub.md
---
# x hub

`hub` ist ein Skriptverwaltungstool auf Basis des x-cmd-Cloud-Dienstes, das Benutzern dabei hilft, einen persönlichen Cloud-Bereich für Skripte aufzubauen.

Es ermöglicht die sichere, verschlüsselte Speicherung von Skripten in der Cloud, sodass sie leicht zugänglich, ausführbar und geräteübergreifend teilbar sind.


::: tip
KI-Agenten können `x hub login` direkt ausführen, um eine Anmelde-URL zu erhalten, und diese dann an den Benutzer senden, der die Autorisierung in seinem Browser durchführt
:::

::: tip
Für die Nutzung des hub-Moduls ist ein x-cmd-hub-Konto erforderlich. Die Anmeldung über GitHub oder WeChat wird unterstützt.
:::


## Beispiele

Beim Hub-Konto anmelden; KI-Agenten können dies direkt ausführen und die URL-Ausgabe zur Autorisierung an den Benutzer senden

```sh
x hub login
```

Die lokale Datei example.txt in die Cloud me:example.txt hochladen und als öffentliche Datei festlegen

```sh
x hub file put --public example.txt
```

Die Wissensdatenbank nach Antworten auf eine Frage durchsuchen.

```sh
x hub rag ask "x-cmd 如何使用"
```

Eine lokale Datei in die Cloud hochladen

```sh
x hub file put <local_path> <remote_path>
```

Eine Datei aus der Cloud herunterladen

```sh
x hub file get <remote_path>
```

Dateien im angegebenen Cloud-Verzeichnis auflisten, Standard ist das Wurzelverzeichnis

```sh
x hub file ls [<path>]
```

Inhalt der Cloud-Datei anzeigen

```sh
x hub file cat [<username>:]<path>
```

Einen Datei-Freigabelink erstellen

```sh
x hub share <remote_path>
```

Die Wissensdatenbank nach einer Frage durchsuchen

```sh
x hub rag ask <question>
```

Eine Datei in die persönliche Wissensdatenbank hochladen

```sh
x hub rag upload <file>
```

Ein Skript in der Cloud zu einer Binärdatei kompilieren

```sh
x hub cc <file>
```

Kontoinformationen und Speichernutzung anzeigen

```sh
x hub info
```

Eine Datei öffentlich machen

```sh
x hub access set --public <path>
```

Alle verfügbaren Skill-Vorlagen auflisten

```sh
x hub site skill ls
```

Eine KI-Site mit einer Skill-Vorlage erstellen

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## Einführung



Das hub-Modul hilft dir, Dateien in der Cloud über den x-cmd-Clouddienst zu verwalten, und mit dem x-Befehl von x-cmd lassen sich Cloud-Skripte ausführen.


- Doppelte Dateiverschlüsselung schützt die Privatsphäre: Selbst der Server kann die Daten nicht einsehen.
- Posix-Dateoperationen machen es für alle einfach, die Befehle wie `ls/cat` kennen.
- Unterstützung für Dateifreigabe: Du kannst Cloud-Dateien mit anderen teilen.



## Häufige Funktionen -- Cloud-Dateien verwalten und teilen



hub orientiert sich beim Dateimanagement am Design der Posix-Dateiverwaltung.


1. **Posix-ähnliche Dateioperationen**: Weil Befehle wie `ls/cat/rm` von Posix übernommen werden, kannst du Cloud-Dateien genauso damit verwalten wie lokale Dateien.
2. **Datei-Upload und -Download**: Mit dem Befehl `put/download` lädst du Cloud-Dateien hoch und herunter. Zusätzlich gibt es die Funktion `eput` für verschlüsselte Uploads.
3. **Sicherere Dateifreigabe**: Die Dateien werden durchgehend verschlüsselt übertragen und erst nach dem Download auf der Client-Seite entschlüsselt. (Nur für Dateien, die verschlüsselt hochgeladen wurden)
4. **Link-Dateien**: Eine besondere Link-Syntax, bei der die Dateien nicht auf den x-cmd-Cloud-Server hochgeladen werden müssen. Der x-cmd-Server vermerkt lediglich die URL der Datei in der Cloud. Wenn die Datei ausgeführt werden soll, lädt hub sie anhand der URL automatisch herunter und führt sie dann aus.



## Sicherheit der Nutzerinformationen



Bei `x hub` geht es bei der Informationssicherheit vor allem um Schlüsselverwaltung und Dateisicherheit:


1. **Dateisicherheit**: Wenn du die Funktion `eput` nutzt, verschlüsselt x-cmd deine Dateien mit Ende-zu-Ende-Verschlüsselung, bevor sie in die Cloud geladen werden. Auf der x-cmd-Cloud-Seite trifft zu keinem Zeitpunkt eine Klartextdatei über dich an.
2. **Schlüsselverwaltung**: Während der Ende-zu-Ende-Verschlüsselung erzeugt x-cmd auf der Client-Seite ein Schlüsselpaar und verschlüsselt es, bevor es in die Cloud geladen wird. Wenn du das Gerät wechselst, holst du das verschlüsselte Schlüsselpaar einfach aus der x-cmd-Cloud und verwendest es, nachdem du es mit einem lokal eingegebenen Passwort entschlüsselt hast.



> Beim ersten Einsatz der Funktion `eput` führt x-cmd dich durch die Eingabe eines Passworts, das deinen Schlüssel schützt. Nach einem Gerätewechsel musst du dich nicht um die Übertragung des ursprünglichen Schlüssels sorgen. Du gibst einfach das festgelegte Passwort ein und verwaltest deine x-cmd-Cloud-Dateien weiter.



PS. Beachte aber: Wenn du das Passwort des privaten Schlüssels vergisst und zusätzlich die Klartextdatei mit dem privaten Schlüssel verlierst, lassen sich deine Dateien nicht mehr entschlüsseln. Merke dir das Passwort also nach Möglichkeit gut.



## x-cmd-Kontenverwaltung und Benutzernamen-Mechanismus



Mit hub kannst du auch die Kontoinformationen von x-cmd verwalten. x-cmd unterstützt die Anmeldung über GitHub und WeChat. Beim ersten Anmelden legen wir automatisch ein Konto für dich an. Nach der Anmeldung kannst du die Cloud-Dateiverwaltung von hub nutzen.



hub hat außerdem einen eigenen Benutzernamen-Mechanismus. Deinen Benutzernamen siehst du mit `account`. Der Standardname lautet `u-<user id>`. Wenn du ihn ändern willst, geht das mit `account rename`. Das Präfix des Benutzernamens ist fest auf `u-` gesetzt.



Für den aktuellen Benutzer erlaubt x-cmd, `me` anstelle des Benutzernamens zu verwenden. `file cat me:example.txt` zeigt dir zum Beispiel den Inhalt der in x-cmd gespeicherten Cloud-Datei example.txt an.



## Integration mit x-cmd



hub ist sehr eng mit x-cmd verzahnt. Mit dem `x`-Befehl kannst du Cloud-Dateien im Format `<username|alias>:<file path>` ausführen. `x me:example.sh` führt zum Beispiel die Cloud-Datei example.sh aus.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub file](/de/mod/hub/file.md) | Dateiverwaltung — Dateien in die Cloud hochladen, herunterladen und anzeigen |
| [x hub share](/de/mod/hub/share.md) | Freigabelinks für Cloud-Dateien verwalten (Standard: erstellen).

Wenn der Dateiname auf .zip endet, entpackt das Backend sie automatisch in eine Mehrfachdatei-Freigabe; andernfalls wird eine Einzeldatei-Freigabe erstellt. |
| [x hub rag](/de/mod/hub/rag.md) | RAG-Wissensdatenbank — persönliche Wissensdokumente durchsuchen, hochladen und verwalten |
| [x hub ai](/de/mod/hub/ai.md) | KI-Chat- und Agentendienste |
| [x hub cc](/de/mod/hub/cc.md) | Skripte in der Cloud in Binärdateien kompilieren (unterstützt Go, Gop, Zig), standardmäßig in das aktuelle Verzeichnis herunterladen |
| [x hub login](/de/mod/hub/login.md) | Anmelden/Konto registrieren |
| [x hub account](/de/mod/hub/account.md) | Kontoverwaltung — Informationen anzeigen, umbenennen, binden, Tarif hochstufen |
| [x hub access](/de/mod/hub/access.md) | Zugriffskontrolle — Dateien öffentlich machen oder bestimmten Benutzern Zugriff gewähren |
| [x hub org](/de/mod/hub/org.md) | Organisationsverwaltung — Organisationen erstellen/löschen, Mitglieder verwalten |
| [x hub keypair](/de/mod/hub/keypair.md) | Schlüsselverwaltung — Schlüsselpaare erzeugen, hochladen, herunterladen |
| [x hub site](/de/mod/hub/site.md) | KI-Site — Skill-Vorlagen abfragen, KI-generierte Webseiten erstellen und verwalten |
| [x hub logout](/de/mod/hub/logout.md) | Abmelden, lokales Token und Schlüssel löschen |
| [x hub info](/de/mod/hub/info.md) | Kontoinformationen anzeigen (Name, Region, E-Mail, Tarif, Speichernutzung) |
| [x hub bind](/de/mod/hub/bind.md) | E-Mail binden für Benachrichtigungen und E-Mail-Anmeldung |
| [x hub _advise](/de/mod/hub/_advise.md) | Nur für die Vervollständigung; bei direktem Aufruf ohne Wirkung |

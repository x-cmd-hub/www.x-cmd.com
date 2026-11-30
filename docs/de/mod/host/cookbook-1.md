---
url: /de/mod/host/cookbook-1.md
---

# x host - Lokale Host-Tabelle verwalten

Das Modul `x host` verwaltet die Zuordnung zwischen lokalen Hostnamen und IP-Adressen und erleichtert damit die lokale Namensauflösung sowie Tests. Es bietet Funktionen zum Ansehen, Hinzufügen, Ändern und Löschen von Host-Zuordnungen.

::: warning
Hinweis:
1. Alle aktuellen Funktionen von `x host` drehen sich um die Datei `/etc/hosts`; manche Systeme verwenden andere Dateien für die Auflösung von Hostnamen, dann kann das Modul `x host` wirkungslos sein.
2. Das Ändern der Datei `/etc/hosts` wirkt sich auf das gesamte System aus und erfordert daher sudo-Berechtigungen.
:::

## Hostname-Zuordnungen ansehen

Mit dem Befehl `cat` siehst du alle aktuellen Zuordnungen von Hostnamen zu IP-Adressen:

```bash
x host cat
```

Kurzform:

```bash
x host
```

## IP-Adresse zu einem bestimmten Hostnamen ermitteln

Mit dem Befehl `get` ermittelst du die IP-Adresse, die in der lokalen Konfiguration einem bestimmten Hostnamen zugeordnet ist:

```bash
x host get localhost
```

Damit wird die zu `localhost` gehörende IP-Adresse ausgegeben. Du kannst `localhost` durch jeden Hostnamen ersetzen, den du abfragen möchtest. Hat der Hostname keine Zuordnung, wird kein Ergebnis ausgegeben. Der Befehl fragt dich nach einem Hostnamen ab, und mit `___x_cmd_host___advise_get_candidate` bekommst du eine Liste möglicher Hostnamen.

## Hostname-Zuordnungen bearbeiten

Mit dem Befehl `ed` fügst du Host-Zuordnungen hinzu, änderst sie oder löschst sie.

### Zuordnungen hinzufügen oder ändern

Verbinde Hostnamen und IP-Adresse mit dem Zeichen `=`, zum Beispiel:

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

Damit wird die Zuordnung für `hub.x-cmd.com` hinzugefügt oder so geändert, dass sie auf `192.168.3.1` zeigt. Existiert `hub.x-cmd.com` bereits, wird dessen IP-Adresse aktualisiert, andernfalls wird eine neue Zuordnung angelegt.

### Zuordnungen löschen

Mit dem Präfix `-` löschst du die Zuordnung eines bestimmten Hostnamens:

```bash
x host ed -hub.x-cmd.com
```

Damit wird die Zuordnung für `hub.x-cmd.com` gelöscht.

## Beispiele für die Verwendung

Hier sind einige Beispiele für den Befehl `x host`:

::::ul
:::li Alle Zuordnungen ansehen
`x host cat`
:::

:::li IP von localhost ermitteln
`x host get localhost`
:::

:::li Zuordnung für hub.x-cmd.com hinzufügen
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li Zuordnung für hub.x-cmd.com löschen
`x host ed -hub.x-cmd.com`
:::
::::

Mit dem Modul `x host` kannst du lokale Zuordnungen von Hostnamen zu IP-Adressen bequem verwalten und so die Konfiguration von lokalen Entwicklungs- und Testumgebungen vereinfachen.

---
url: /de/mod/hub/cookbook-1.md
---

# Ohne USB, ohne Git — Skripte in der Cloud, x me:script.sh läuft überall

Du hast ein Skript auf dem einen Rechner fertig geschrieben, und auf dem anderen öffnest du einfach das Terminal und startest `x me:dev.sh`, um dort weiterzumachen. Kein USB-Stick, kein Git, kein Reibungsverlust – solange der Rechner x-cmd hat, wartet dein Skript schon auf dich.

Das liefert `x hub`: Skripte in der Cloud, ein Befehl zum Ausführen.

## Schnellstart

### Schritt 1: Anmelden

```bash
x hub login
```

Anmeldung über GitHub oder WeChat. Das Konto wird bei der ersten Nutzung automatisch angelegt.

### Schritt 2: Skript hochladen

```bash
x hub file put example.sh me:example.sh
```

Lädt die lokale `example.sh` unter dem Pfad `me:example.sh` in die Cloud hoch (`me:` ist die Abkürzung für deinen Benutzernamen).

### Schritt 3: Aus der Cloud holen und ausführen

```bash
x me:example.sh
```

x-cmd holt das Skript automatisch aus der Cloud und führt es lokal aus – es fühlt sich genau an wie ein lokales Skript.

## Häufige Fragen

### Q: Wie funktioniert der Pfad einer Cloud-Datei?

In `me:example.sh` steht `me:` als Abkürzung für deinen Benutzernamen – das entspricht `your-username:example.sh`. Wenn du mit einer Kollegin oder einem Kollegen teilst, ersetzt du `me` durch deinen tatsächlichen Benutzernamen (z. B. `u-123456:example.sh`).

### Q: Wie kann eine Kollegin oder ein Kollege mein Skript ausführen, wenn x-cmd fehlt?

Bitte sie oder ihn, es zu installieren – ein Befehl genügt:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Nach der Installation kann sie oder er `x u-xxx:script.sh` mit deinem Skript ausführen.

### Q: Was ist der Unterschied zwischen privaten und öffentlichen Dateien?

Uploads sind standardmäßig privat (nur du siehst sie). Zum Teilen hängst du beim Hochladen `--public` an:

```bash
x hub file put --public example.sh me:example.sh
```

Hinweis: Auch mit `--public` kann nur du `x me:script.sh` ausführen. Damit eine Kollegin oder ein Kollege dein Skript ausführen kann, musst du deinen Benutzernamen weitergeben.

---
url: /de/mod/top.md
---
# x top

Mit einer erweiterten interaktiven Benutzeroberfläche Echtzeit-Prozessinformationen anzeigen.

Verwendet automatisch bottom (btm) für eine bessere Visualisierung, sofern verfügbar.

Fällt in Nicht-TTY-Umgebungen auf den Systembefehl top zurück.


::: tip Im interaktiven Modus wird bottom automatisch heruntergeladen. Wenn Sie es deinstallieren möchten, können Sie den Befehl 'x env gc bottom' verwenden.
Weitere Informationen zu bottom finden Sie unter https://x-cmd.com/pkg/bottom
:::


## Beispiele

Beispiel: Interaktiven Prozessbetrachter mit bottom starten

```sh
x top
```

Beispiel: Bottom-Prozessbetrachter explizit starten

```sh
x top btm
```

Beispiel: Systemtop-Befehl direkt ausführen

```sh
x top --
```

Beispiel: bottom im Basis-Modus starten

```sh
x top btm --basic
```

Beispiel: Prüfen, ob die Ausgabe weitergeleitet wird, sonst auf Systemtop zurückfallen

```sh
echo test | x top
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x top btm](/de/mod/top/btm.md) | Bottom-Prozessbetrachter starten |
| [x top --](/de/mod/top/--.md) | Systemtop-Befehl direkt ausführen |

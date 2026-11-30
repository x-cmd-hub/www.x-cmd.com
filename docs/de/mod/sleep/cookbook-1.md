---
url: /de/mod/sleep/cookbook-1.md
---

# Zeitgesteuerte Aufgaben ohne Crontab | x sleep

Muss eine Aufgabe regelmäßig laufen, aber keine Lust auf das Einrichten von Crontab haben? Die Syntax ist verwirrend und man macht leicht Fehler.

`x sleep` ist ein Werkzeug aus dem x-cmd für wiederkehrende Aufgaben. **Kein Crontab nötig** – ein Befehl erledigt deine wiederkehrenden Aufgaben.

## Schnellstart

```bash
# Befehl alle 5 Sekunden ausführen
x sleep schd -i 5s -- echo "tick"

# Befehl alle 5 Sekunden ausführen, nach 10 Durchläufen stoppen
x sleep schd -i 5s -n 10 -- echo "tick"

# Backup-Skript jede Stunde ausführen
x sleep schd -i 1h -- backup.sh
```

- Mit `Ctrl + C` stoppst du die wiederkehrende Aufgabe.
- Zeitformat: `s` (Sekunden), `m` (Minuten), `h` (Stunden), `d` (Tage)

## Typische Anwendungsfälle

### Anwendungsfall 1: Wiederkehrende Erinnerung (alle 25 Minuten)

```bash
x sleep schd -i 25m -- say "Machen Sie eine Pause"
```

:::tip
macOS-Nutzer: Der Befehl `say` kann dir eine Spracherinnerung geben, eine Pause zu machen!
:::

### Anwendungsfall 2: Schleifen testen (alle 10 Sekunden)

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` bedeutet: nach 5 Durchläufen automatisch stoppen.

### Anwendungsfall 3: Logs überwachen (jede Sekunde)

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Vergleich mit Crontab

| Anforderung | Crontab | x sleep schd |
|-------------|---------|--------------|
| Alle 5 Sekunden | ❌ Nicht unterstützt | `x sleep schd -i 5s cmd` |
| Jede Minute | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| Jede Stunde | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| Täglich um Mitternacht | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## FAQ

### F: Was ist der Unterschied zu Crontab?

Die wichtigsten Unterschiede:
- **Einfacher**: Du musst dir keine komplexe Zeit-Syntax merken
- **Auf Sekundenebene**: Crontab kommt in Minuten, schd unterstützt Sekunden
- **Temporär**: Kein Bearbeiten von Konfigurationsdateien nötig, ideal für temporäre Aufgaben
- **Abbrechbar**: Mit Ctrl+C jederzeit stoppen, Crontab muss manuell entfernt werden

### F: Stoppt die Aufgabe, wenn ich das Fenster schließe?

Ja, sie stoppt. `x sleep schd` läuft als Vordergrundprozess und endet, wenn das Fenster geschlossen wird. Um es im Hintergrund zu starten, kombiniere es mit `nohup`:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```

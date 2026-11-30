---
url: /de/mod/htop/cookbook-1.md
---

# x htop - Werkzeug zur Systemüberwachung in Echtzeit

## htop schnell installieren und nutzen

htop ist ein mächtiges interaktives Werkzeug zur Systemüberwachung, das Prozesse, CPU, Arbeitsspeicher, Festplatte und Netzwerk in Echtzeit anzeigt. Das Modul `x htop` vereinfacht Installation und Nutzung von htop, sodass du auch in Umgebungen ohne vorinstalliertes htop schnell startest. Es nutzt `pixi` (einen schnellen Paketmanager – Details findest du unter [https://prefix.dev/](https://prefix.dev/) oder per `x pixi --help`) und erledigt die Installation automatisch im Hintergrund.

### Schnellstart

```bash
x htop
```

Damit startet eine interaktive Prozessansicht, die die verschiedenen Arten von Prozessen farblich unterscheidet und dir einen klaren Blick auf die Systemressourcen gibt.

So installiert und startet htop sich automatisch (falls nötig) und zeigt die Systemressourcen in Echtzeit an. Mit den eingebauten Befehlen von htop kannst du navigieren und arbeiten, etwa nach Prozessen sortieren oder Details ansehen.

<!-- ![x htop](/de/image/mod/htop.1.webp) *(Der Screenshot sollte durch ein echtes Bild ersetzt werden)* -->

### Argumente direkt an den Originalbefehl übergeben

`x htop` erlaubt dir, Argumente direkt an den Befehl htop weiterzureichen. Um zum Beispiel die Hilfe von htop anzuzeigen:

```bash
x htop -- -h        # Entspricht direkt dem Aufruf von `htop -h`.
x htop -- -u user   # Zeigt nur die Prozesse des angegebenen Benutzers
```

## Funktionen

*   **Interaktive Oberfläche**: Maus- und Tastaturbedienung
*   **Farbige Anzeige**: CPU- und Arbeitsspeichernutzung auf einen Blick
*   **Prozessbaum**: Stellt die Beziehungen zwischen den Prozessen dar
*   **Aktualisierung in Echtzeit**: Aktualisiert die Daten dynamisch

::: tip
In der htop-Oberfläche:
- Drücke `P`, um nach CPU zu sortieren
- Drücke `M`, um nach Arbeitsspeicher zu sortieren
- Drücke `T`, um nach Laufzeit zu sortieren
- Drücke `F5`, um die Prozessbaum-Ansicht ein- und auszuschalten
:::

## Zusammenfassung

Das Modul `x htop` bietet einen einfachen und bequemen Weg, htop zur Überwachung der Systemressourcen einzusetzen. Dank der pixi-Unterstützung entfällt das umständliche manuelle Installieren von htop, und du kannst die htop-Befehle samt ihren Parametern direkt verwenden. Damit ist `x htop` ein effizientes und leicht zu bedienendes Werkzeug zur Systemüberwachung.

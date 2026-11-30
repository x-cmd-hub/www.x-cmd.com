---
url: /de/mod/ps/cookbook-1.md
---

# x ps - Dein Prozessbrowser der nächsten Generation

In Linux- oder macOS-Systemen ist der Befehl `ps` ein alter Bekannter, wenn es darum geht, laufende Prozesse anzusehen. Manchmal ist die rohe `ps`-Ausgabe aber informationslastig und nicht besonders intuitiv zum Filtern und Bedienen. Mit `x ps` kannst du deine Systemprozesse auf modernere und freundlichere Weise verwalten und durchschauen. `x ps` liefert nicht nur übersichtliche Prozessinformationen, sondern ermöglicht auch interaktive Bedienung und einen einfachen Wechsel des Ausgabeformats.

## Interaktiver Prozessbrowser: `x ps`

Zu müde, im Terminal durch lange Prozesslisten zu scrollen? Führe einfach den Befehl `x ps` aus und er startet einen interaktiven Prozessbrowser für dich!

```sh
x ps
```

![ps.1_1](/de/image/mod/ps.1_1.webp)
<!-- *(Diagramm: Die tatsächliche Oberfläche zeigt Prozessliste und Bedienoptionen)* -->

Diese interaktive Oberfläche (in der Regel auf Basis von `x csv app`) zeigt die Prozessinformationen in einer klaren Tabellenform an, etwa PID, CPU-Auslastung, Speicherverbrauch, Startzeit, Befehlsdetails und mehr. Noch besser: Du kannst:

:::: ul
::: li **Navigieren**
Bewege dich mit den Pfeiltasten durch die Prozessliste.
:::
::: li **Einen Prozess bearbeiten**
Nachdem du eine Zeile ausgewählt hast, zeigt sich meist ein Menü, das Folgendes anbietet:

- Details zu dieser PID einsehen
- Signale senden (TERM, INT, KILL, …)
- Weitere Schnellaktionen ausführen

:::
::::

::: tip
Das ist, als hättest du deinem `ps`-Befehl ein grafisches Frontend verpasst – er läuft aber weiterhin in deinem Terminal: leicht und effizient.
:::

## CSV-Ausgabe: `x ps --csv`

Wenn du Prozessinformationen für Skriptverarbeitung, Datenanalyse oder den Import in eine Tabellenkalkulation brauchst, ist das CSV-Format (Comma-Separated Values) ohne Zweifel die beste Wahl. `x ps` bietet die bequeme Option `--csv`, um Prozessinformationen mit einem einzigen Befehl in strukturiertes CSV-Format umzuwandeln.

```sh
x ps --csv
```

![ps.1_2](/de/image/mod/ps.1_2.webp)
<!-- *(Diagramm: zeigt die Ergebnisse von ps aux, konvertiert in das CSV-Format)* -->

::: tip
Diese formatierte Ausgabe ist für nachgelagerte automatisierte Verarbeitung sehr praktisch.
:::

## Pipes und JSON-Ausgabe: `ps -ef | x ps --tojson`

Die Stärke von `x ps` liegt auch darin, dass es sich über Pipes perfekt mit klassischen `ps`-Kommandos und anderen Werkzeugen verbinden lässt. Wenn du an die Ausgabe von `ps -ef` gewöhnt bist oder Prozessinformationen für API-Aufrufe oder Webanwendungen ins JSON-Format konvertieren musst, ist `x ps` mühelos zur Hand.

```sh
ps -ef | x ps --tojson
```

![ps.1_3](/de/image/mod/ps.1_3.webp)
<!-- *(Diagramm: zeigt die Ausgabe von ps -ef, konvertiert in das JSON-Format)* -->

Dieser Befehl erledigt mehrere Dinge:

1.  `ps -ef`: Zuerst wird das Standardkommando `ps -ef` ausgeführt und die rohen Prozessinformationen ausgegeben.
2.  `|`: Die Ausgabe von `ps -ef` wird über eine Pipe an den nächsten Befehl übergeben.
3.  `x ps --tojson`: `x ps` empfängt die Eingabe aus der Pipe und wandelt sie intelligent in das JSON-Format um. Intern versucht es, die Eingabe zunächst in ein ps-artiges Format zu parsen, konvertiert sie dann in CSV und erzeugt schließlich JSON.

---

`x ps` verbessert die Benutzbarkeit und Funktionalität des klassischen `ps`-Befehls erheblich, indem es eine interaktive Oberfläche und flexible Formatkonvertierung bereitstellt. Ob bei der täglichen Prozessverwaltung oder für komplexere Skriptautomatisierung – `x ps` hilft dir, dein Kommandozeilenerlebnis effizienter und angenehmer zu gestalten. Probiere es jetzt aus!

---
url: /de/mod/btop/cookbook-1.md
---

# x btop - Systemressourcen in Echtzeit überwachen

## Einführung

Das Modul `x btop` bietet einen bequemen Weg, deine Systemressourcen zu überwachen: CPU, Arbeitsspeicher, Festplatte, Netzwerk und Prozesse. Es nutzt bevorzugt das lokal installierte Kommando `btop`. Ist `btop` auf deinem System nicht installiert, lädt `x btop` es automatisch herunter und startet es über `pixi` (Linux/macOS) oder `scoop` (Windows) – eine manuelle Installation ist nicht nötig und deine Systemumgebung bleibt unberührt.


## Schnellstart

Führe einfach den folgenden Befehl aus, um `btop` zu starten:

::::ul
::: li `x btop` starten

```bash
x btop
```
:::

::::

Damit startet `btop` und zeigt die Systemressourcen in Echtzeit an. Du kannst `btop` mit Maus oder Tastatur bedienen, um genauere Informationen zu sehen.


### btop-Befehle direkt ausführen

Mit dem Parameter `--` kannst du Argumente direkt an `btop` übergeben:

::::ul
::: li Flags mit `--` an `btop` übergeben

```bash
x btop -- -h  # Entspricht btop -h, zeigt die Hilfe an
```
:::

::::

So kannst du alle Funktionen und Optionen von `btop` nutzen.


### Geplante Erweiterungen

Wir planen, künftig weitere Funktionen hinzuzufügen, zum Beispiel:

::::ul
:::li **Eigene Konfiguration:** Erlaubt Nutzern, Anzeige und Parameter von `btop` anzupassen.
:::li **Datenexport:** Exportiert die Monitoring-Daten von `btop` in Dateien.
:::



:::
::::

## Integration mit anderen Werkzeugen

`x btop` fügt sich nahtlos in andere `x-cmd`-Module ein. Du kannst die Ausgabe von `x btop` zum Beispiel mit anderen Werkzeugen kombinieren und dir so mächtigere Monitoring- und Analysewerkzeuge bauen.


## Zusammenfassung

`x btop` bietet einen einfachen, aber mächtigen Weg, deine Systemressourcen zu überwachen. Ob `btop` auf deinem System installiert ist oder nicht – du bekommst damit mühelos Echtzeit-Informationen über dein System. Probiere `x btop` aus und entdecke seine Funktionen.

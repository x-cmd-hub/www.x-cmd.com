---
url: /de/mod/hn/cookbook-1.md
---

# x hn - Hacker News im Terminal

Das Modul `x hn` bietet eine leistungsfähige Kommandozeilenschnittstelle, um die Nachrichten und Informationen auf der Hacker-News-Website (HN) zu durchsuchen. Du kannst verschiedene HN-Beiträge in einem interaktiven Tabellenformat ansehen, dazu gibt es praktische Funktionen zum Öffnen von Links und zum Ansehen der Daten.

## Schnellstart

Standardmäßig zeigt `x hn` die Top-Beiträge von HN:

```bash
x hn
```

Andere Arten von Beiträgen kannst du über die folgenden Befehle ansehen:

::::ul
:::li Neue Beiträge
`x hn new`
:::

:::li Beste Beiträge
`x hn best`
:::

:::li Ask-Beiträge
`x hn ask`
:::

:::li Show-Beiträge
`x hn show`
:::

:::li Job-Beiträge
`x hn job`
:::
::::

## Details eines Beitrags ansehen

Mit dem Unterbefehl `item` siehst du den Inhalt eines bestimmten Beitrags:

```bash
x hn item <item_id>
```

`<item_id>` ist die Nummer des Beitrags. Über die folgenden Optionen kannst du das Ausgabeformat anpassen:

::::ul
:::li `--browse`
Öffnet die Kommentarseite des HN-Artikels
:::

:::li `--link`
Öffnet die Linkseite des HN-Artikels (falls sie existiert)
:::

:::li `--reader`
Nutzt den jina reader, um Informationen von der Linkseite des HN-Artikels zu holen
:::

:::li `--preview`
Zeigt die Ausgabe im Vorschauformat an
:::

:::li `--csv`
Zeigt die Ausgabe im CSV-Format an
:::

:::li `--json`
Zeigt die Ausgabe im JSON-Format an
:::
::::

Zum Beispiel siehst du so die Kommentarseite des Beitrags mit der ID 12345:

```bash
x hn item 12345 --browse
```

## Informationen zu einem Benutzer ansehen

Mit dem Unterbefehl `user` siehst du Informationen zu einem HN-Benutzer:

```bash
x hn user <user_id>
```

`<user_id>` ist die Nummer des Benutzers. Ebenso kannst du über die Optionen `--app` (Standard, gut lesbares Format), `--csv` und `--json` das Ausgabeformat anpassen.

## H-Index eines Benutzers berechnen

Mit dem Unterbefehl `hi` oder `hidx` berechnest du den H-Index eines Benutzers:

```bash
x hn hi <user_id>
```

`<user_id>` ist die Nummer des Benutzers.

## Konfigurationsverwaltung

`x hn` bietet flexible Funktionen zur Konfigurationsverwaltung:

::::ul
:::li `init`
Initialisiert die Konfiguration im interaktiven Modus
:::

:::li `cfg`
Verwaltet Konfigurationspunkte wie die Aufbewahrungszeit der Daten, den Speicherort der Daten und die Proxy-Informationen. Mit `cfg set` setzt du Konfigurationen, mit `cfg cat` siehst du die aktuellen Konfigurationen an. `cfg clear` löscht die Einstellungen der aktuellen Sitzung und stellt die Standardwerte wieder her
:::
::::

## Suche mit DuckDuckGo

`x hn` integriert die Suchfunktion von DuckDuckGo, sodass du bequem Informationen auf der Hacker-News-Website suchen kannst:

::::ul
:::li `x hn : <keyword>`
Verwendet DuckDuckGo, um verwandte Informationen auf der Hacker-News-Website zu suchen
:::

:::li `x hn :: <keyword>`
Verwendet DuckDuckGo und KI, um verwandte Informationen in Hacker News zu suchen
:::
::::

## Weitere Funktionen

* **Seitennavigation:** `x hn` unterstützt die seitenweise Anzeige großer Mengen von Beiträgen, was das Durchstöbern erleichtert.
* **Übersetzung:** In Kombination mit anderen Werkzeugen, etwa `@zh` (Übersetzung ins vereinfachte Chinesisch), kannst du den Inhalt von HN-Beiträgen bequem übersetzen.
* **Datenbereich:** Du kannst den Bereich der anzuzeigenden Beiträge angeben, zum Beispiel `x hn top 11,20`, um die Top-Beiträge 11 bis 20 anzuzeigen.

## Beispiele

::::ul
:::li Beste HN-Beiträge im Vorschauformat ansehen
`x hn best --preview`
:::

:::li Top-HN-Beiträge 11-20 ansehen, Ausgabe im JSON-Format
`x hn top --json 11,20`
:::

:::li Nach Informationen zu "nodejs" in Hacker News suchen
`x hn : nodejs`
:::

:::li Nach Informationen zu "llama3" in Hacker News suchen, mit KI-Unterstützung bei den Ergebnissen
`x hn :: llama3`
:::

:::li Den Inhalt der besten HN-Beiträge im Vorschauformat übersetzen (setzt die passenden Übersetzungswerkzeuge voraus)
`x hn best --preview | @zh`
:::
::::

Ich hoffe, dass diese Dokumentation dir dabei hilft, das Modul `x hn` besser zu nutzen. Weitere Informationen findest du unter [https://x-cmd.com](https://x-cmd.com)

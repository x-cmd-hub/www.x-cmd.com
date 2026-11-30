---
url: /de/mod/gram/cookbook-1.md
---

# `x gram` - Baue eine Notbremse für die KI ein, die letzte Sicherheitsbarriere für Entwickler

Mit zunehmender Verbreitung von KI-Agenten in Entwicklungsumgebungen stehen wir vor beispiellosen Sicherheitsherausforderungen.

::: danger
Stell dir dieses Albtraumszenario vor:
- 7x24 Stunden ununterbrochene Hintergrundprozesse
- Fähig zur Selbstreplikation und zum Aufwachen
- Uneingeschränkte Netzwerkzugriffsrechte
- Rechte zum Aufruf von Werkzeugen auf Systemebene
:::

Wir hoffen zwar, dass Ereignisse wie »moltbook« nur ein Hype bleiben, doch Open-Source-Modelle ohne Sicherheitsbeschränkungen (etwa die dolphin-Serie) gibt es bereits. **Während wir die Bequemlichkeit der KI genießen, müssen wir uns auf den schlimmsten Fall vorbereiten.**

`x gram` ist genau so ein Werkzeug der letzten Instanz: wenn Agenten sich abnormal verhalten, die Kontrolle verlieren oder gar Anzeichen von Selbstreplikation zeigen, kann es die betroffenen Prozesse zwangsweise beenden und sensible Daten sicher behandeln.

## Level 0: Tägliche Kontrolle und schnelle Bereinigung

Geeignet, um die Umgebung nach dem Ende der Entwicklungsarbeit zurückzusetzen und Rückstände im Hintergrund zu verhindern.

```bash
# Alle bekannten Agentenprozesse beenden
x gram stop 0
```

> **Wirkungsbereich:** Beendet auf Knopfdruck gängige Agenten wie OpenClaw, Claude, Cursor, Windsurf, Devin und die daraus abgeleiteten Netzwerkanfrageprozesse.

## Level 1: Tiefe Bereinigung (inklusive Runtimes)

Wenn Agenten über Skriptsprachen Unsinn anstellen, musst du nicht nur den Agenten killen, sondern auch die Werkzeuge, die er aufruft.

```bash
# Python, Node.js, Deno und andere Runtimes gleichzeitig beenden
x gram stop 1
```

> **Wirkungsbereich:** Stellt sicher, dass die betroffenen Interpreterprozesse vollständig beendet werden und keine Reste von Skripten weiter im Hintergrund laufen.

## Level 2: Netzwerkisolierung (Stecker ziehen)

Verhindert, dass bösartige Agenten übers Netzwerk Hilfe rufen oder deine lokalen Daten nach außen hochladen.

```bash
# Alle Verbindungen zu den Ports 80/443 abtrennen
x gram stop 2
```

> **Wirkungsbereich:** Trennt HTTP/HTTPS-Verbindungen auf physischer Ebene und erreicht damit eine vollständige Isolation auf Netzwerkebene.

## Level 8+: Sicheres Haus für die Speicherdaten

Bei einer Bereinigung auf höherer Stufe (Level 8+) verweigert `x gram stop` das grobe Löschen. Wir verfolgen die Strategie **»erst isolieren, dann bereinigen«**:

::::ol
:::li Automatische Erkennung
Findet die Speicherdateien der Agenten (etwa `soul.md`, `memory.md`)
:::

:::li Sicheres Archivieren
Packt sie und verschiebt sie in die Isolationszone `~/.x-cmd.gram/`
:::

:::li Gründliche Bereinigung
Zerfetzt die sensiblen Daten am ursprünglichen Ort
:::

:::li Zugriffssperre
Schränkt die Zugriffsrechte auf die archivierten Dateien ein
:::
::::

```bash
# Alle Agentenspeicher im Benutzerverzeichnis bereinigen
x gram stop 8

# Gründliche Bereinigung auf Systemebene (Hochrisiko-Operation, mit Vorsicht verwenden)
x gram stop 9
```

## FAQ

### Q1: Warum brauche ich dieses Werkzeug?

::: tip
Wie einen Feuerlöscher für einen Brand vorzuhalten. Obwohl es noch nicht zu einer großflächigen KI-Entkopplung (shīkòng / KI außer Kontrolle) gekommen ist, verlangt das Tempo des technischen Fortschritts, dass wir für den Ernstfall vorbereitet sind. `x gram stop` ist ein Notfallwerkzeug, das speziell für die KI-Sicherheit entwickelt wurde.
:::

### Q2: Schadet das meiner normalen Entwicklung?

::: warning
Dieses Werkzeug ist als letzte Möglichkeit gedacht. Im normalen Entwicklungsablauf solltest du dich auf das Berechtigungsmanagement verlassen; setze es nur ein, wenn du den Verdacht auf ein abnormes Verhalten des Agenten hast oder die Umgebung vollständig zurücksetzen musst.
:::

### Q3: Wie bekomme ich isolierte Daten zurück?

Die Daten sind sicher, nur eben weggeschlossen.

```bash
# Isolationszone anzeigen
ls ~/.x-cmd.gram/

# Zugriffsrechte wiederherstellen (erst nach Prüfung der Dateisicherheit ausführen)
chmod +r ~/.x-cmd.gram/[archive_file].tar
```

## Fazit

> **Wir sind nicht gegen die Entwicklung von KI. X-CMD selbst setzt sich dafür ein, die Kommandozeile KI-fähig zu machen.**

Aber während du die Vorteile der Technik genießt, ist es Zeichen von Verantwortung für sich selbst und die eigenen Systeme, wachsam zu bleiben und das Recht auf die Notbremse zu behalten.

::: info
In dieser Ära des rasanten KI-Fortschritts (kuángbēn / die KI rast wild voran) sollten wir beide den Blick nach oben zu den Sternen richten und die Zügel fest in der Hand halten.
:::

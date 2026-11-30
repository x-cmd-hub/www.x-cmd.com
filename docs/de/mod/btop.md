---
url: /de/mod/btop.md
---
# x btop

btop (https://github.com/aristocratos/btop) ist ein Ressourcenmonitor, der

Auslastung und Statistiken für Prozessor, Arbeitsspeicher, Festplatten,

Netzwerk und Prozesse anzeigt.

Dieses Modul bevorzugt den lokalen btop-Befehl. Ist er nicht verfügbar,

wird btop ohne Installation über pixi (Linux/macOS) heruntergeladen und ausgeführt,

sodass Ihre Umgebung unverändert bleibt. Unter Windows wird es über scoop installiert.



Wichtige Funktionen für die Speicheranalyse:
- Preset 1: Prozesszentrierte Ansicht mit detailliertem Speicher pro Prozess
- Interaktives Filtern: Prozesse nach Name oder PID filtern
- Nach Speicher sortieren: 'm' drücken, um nach Speichernutzung zu sortieren
- Tastenkürzel: 'p' / 'Shift+p' wechseln durch 4 Preset-Ansichten
- Hilfebereich: '?' drücken für alle Tastenkürzel


::: tip 【Schnelles Umschalten der btop-Voreinstellungsansichten】
btop bietet 4 Voreinstellungsansichten, die so umgeschaltet werden:


1. Start mit Voreinstellung: x btop -p &lt;num&gt;

   -p 0: Standardansicht (alle Ressourcen)

   -p 1: Prozesszentrierte Ansicht (ideal für die Speicheranalyse)

   -p 2: CPU-zentrierte Ansicht

   -p 3: Netzwerkzentrierte Ansicht


2. Umschalten zur Laufzeit:
   - 'p' drücken: nächste Voreinstellung
   - 'Shift+p' drücken: vorherige Voreinstellung



【Bewährte Praktiken für die Speicheranalyse】


1. Starten mit: x btop -p 1 (prozesszentrierte Ansicht)
2. 'm' drücken, um nach Speichernutzung zu sortieren
3. Nach Prozessnamen filtern (z. B. 'chrome')
4. '?' drücken für weitere Tastenkürzel



Häufige Tastenkürzel:

  m     - Nach Speicher sortieren

  c     - Nach CPU sortieren

  n     - Nach Prozessnamen sortieren

  /     - Suchfilter

  f     - Aktualisierungen einfrieren

  ?     - Hilfebereich

  q     - Beenden
:::


## Beispiele

btop starten, um Systemressourcen in Echtzeit anzuzeigen

```sh
x btop
```

Mit prozesszentrierter Ansicht starten (ideal für die Speicheranalyse)

```sh
x btop -p 1
```

btop-Hilfe anzeigen

```sh
x btop -- -h
```

Mit CPU-zentrierter Voreinstellung starten

```sh
x btop -- --preset 2
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x btop --](/de/mod/btop/--.md) | Den Befehl 'btop' direkt ausführen |

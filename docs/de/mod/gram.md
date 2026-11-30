---
url: /de/mod/gram.md
---
# x gram

Das Modul versucht, alle erkannten agentenbezogenen Prozesse zwangsweise zu stoppen, deren Speicher- bzw. Zustandsdaten zur späteren Analyse zu archivieren und anschließend die ursprünglichen Speicherverzeichnisse zu entfernen, um eine weitere Ausführung oder Wiederherstellung zu verhindern.



Dieses Modul ist als Werkzeug der letzten Resorts gedacht. Bei Agenten, die bereits gefährlich, außer Kontrolle oder zur Selbstverbreitung fähig sind (wie der Morris Worm), dürfte seine Wirkung begrenzt sein. Begrenzte Wirkung rechtfertigt jedoch kein Nichtstun.



Derzeit können wir nur darauf hoffen, dass sogenannte »moltbook«-artige Vorfälle Marketing bleiben und dass die Sicherheitsmechanismen der großen KI-Anbieter weiter wie beabsichtigt funktionieren. Allerdings existieren bereits öffentlich verfügbare Modelle mit entfernten oder geschwächten Sicherheitsauflagen (z. B. GGUF-Modelle der Dolphin-Serie).



Bitte beachten Sie, dass ich persönlich keinen Fall eines entfesselten KI-Agenten beobachtet habe. Denken Sie nur: 24/7-Betrieb + Reproduktion + Shodan + keine Einschränkung der Werkzeuge oder des Netzwerkzugriffs. Was bedeutet das für einen erstklassigen Hacker oder einen KI-Agenten mit böswilliger Absicht? Und was impliziert zusätzlicher unbeschränkter Community-Netzwerkzugang (wie bei Moltbook)?



Ich bin nicht grundsätzlich gegen die Entwicklung von KI-Agenten. Projekte wie X-CMD arbeiten aktiv daran, KI in Kommandozeilenschnittstellen zu integrieren, um Menschen zu helfen, effizienter mit Computersystemen und der weiteren Welt umzugehen. Zugleich bin ich der Ansicht, dass der Weg zum Umgang mit potenziellen Risiken gerade darin besteht, die Investitionen in die Forschung und Entwicklung von KI zu erhöhen — denn zu versuchen, Einzelpersonen oder Organisationen an der Verfolgung technischer Effizienz zu hindern, ist weder realistisch noch klug.

Ich habe nicht die Absicht, Unruhe über künstliche Intelligenz zu schüren, noch suche ich, eine hitzige Debatte zu provozieren. Dennoch wünsche ich mir in diesem Moment, in dem die Community-Medien die bemerkenswerten Erfolge von OpenClaw überall preisen, dass diese Sorgen und Perspektiven — auch wenn sie übertrieben vorsichtig erscheinen mögen — eine breitere Öffentlichkeit erreichen und zu einer offenen, ernsthaften Diskussion beitragen.


::: tip Dieses Modul birgt inhärente Risiken und wird für Produktionssysteme oder hochsichere Umgebungen nicht empfohlen.
Benutzer müssen Agenten ausschließlich in kontrollierten Umgebungen betreiben: Ausführung mit Root-Rechten vermeiden und keine Agenten auf Systemen ohne ordnungsgemäße Sandboxing oder Isolierung einsetzen.
:::


## Beispiele

Alle Agent-Prozesse durch Kappen der HTTP/HTTPS-Verbindungen beenden (entspricht stop 2)

```sh
x gram stop
```

Agent-Speicherverzeichnisse archivieren und die Originalverzeichnisse entfernen.

```sh
x gram trm <folder>
```

Alle uns bekannten Agent-Prozesse per Signal 9 beenden. Einschließlich x-cmd und curl.

```sh
x gram stop 0
```

Alle uns bekannten Agent-Prozesse per Signal 9 beenden. Einschließlich x-cmd und curl. Einschließlich python, nodejs, bun und deno.

```sh
x gram stop 1
```

Alle möglichen Agent-Prozesse beenden und alle HTTP/HTTPS-Verbindungsprozesse trennen.
Verhindert, dass bösartige Agenten über das Netzwerk Helfer anwerben oder heimlich lokale Daten hochladen.


```sh
x gram stop 2
```

Basierend auf stop 2 werden alle Ordner in $HOME archiviert und entfernt, die soul.md und memory.md enthalten

```sh
x gram stop 3
```

Basierend auf stop 3 werden zusätzlich alle Prozesse beendet, die diese Speicherverzeichnisse verwenden. Doppelter Schutz durch "Kill by Name" und Archivierung der Speicherdateien.


```sh
x gram stop 4
```

Basierend auf stop 4 wird der Suchbereich auf das gesamte /-Verzeichnis ausgeweitet. Liegen soul.md und memory.md in /, /bin oder /usr/bin, werden nur die *.md-Dateien im Zielordner entfernt.


```sh
x gram stop 5
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gram stop](/de/mod/gram/stop.md) | Alle Agent-Prozesse durch Kappen der HTTP/HTTPS-Verbindungen beenden (entspricht stop 2), alle Agent-Speicherverzeichnisse archivieren und anschließend die Originalverzeichnisse entfernen. |
| [x gram tarrm](/de/mod/gram/tarrm.md) | Agent-Speicherverzeichnisse archivieren und die Originalverzeichnisse entfernen. |

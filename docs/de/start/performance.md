---
url: /de/start/performance.md
---

# Leistung

Die Leistungsziele von X-CMD wollen Funktionalität und Effizienz ausbalancieren:

::::ul
:::li Kompatibilität mit eingebetteten Systemen
Sorgt dafür, dass die Arbeit auf ressourcenarmen eingebetteten Linux-Systemen (wie Raspberry Pi 3/4) reibungslos funktioniert und ein gutes Nutzungserlebnis bietet. Das ist das primäre Ziel.
:::

:::li Schnelles Laden
Ziele für einen schnellen Start:
- Die vollständige Ladezeit in interaktiven Umgebungen überschreitet 150ms nicht
- In Skriptumgebungen nicht mehr als 30ms
- Idealerweise 45ms bzw. 15ms auf einem MacBook M3
:::
::::

Derzeit werden Tests mit eingebetteten Systemen hauptsächlich auf Raspberry Pi 3/4 mit relativ knappen Ressourcen durchgeführt. Nach der Stabilisierung des Produkts wird die Leistung kontinuierlich optimiert. Das Ziel von X-CMD ist, auf verschiedenen Linux-Eingebetteten Geräten stabil zu laufen und ein gutes CLI-Erlebnis zu bieten.

## Leistungssicht: einige natürliche Architekturvorteile

In der [FAQ zu den Designprinzipien](/de/start/design-faq#pure-shell-and-awk-wont-performance-be-poor-and-wont-it-waste-power.md) haben wir eine kurze FAQ-Antwort gegeben. Hier erweitern wir diese Punkte zu vollständigen Perspektiven - sie sind Architektur-Überlegungen und keine Benchmark-Daten.

### Netzwerk-IO dominiert; die String-Arbeit der Shell ist nicht der Engpass

Das meiste, was x-cmd zusammenfügt, ist IO-gebunden, oft Netzwerk-IO. Bei diesen Aufgaben dominiert die Netzwerkwartezeit die Kosten (typischerweise 200ms–2s); die String-Verarbeitung der Shell im selben Pfad bleibt unter 10ms - vernachlässigbar gegenüber der Netzwerkwartezeit.

### Die Startkosten werden durch reines Shell umgangen

Selbst in Bereichen, in denen C und Verwandte glänzen, ist die Shell nicht zwangsläufig langsamer. Jede Aufgabe, die als Shell-Prozess gestartet wird, kostet einen fork/exec-Aufwand (typischerweise 3–10ms). Aber eine einfache Aufgabe in reinem Shell kann in weniger als 1ms Rechenzeit fertig sein. Das ist nicht Shell gegen C - es ist so, dass es keine Startkosten pro Aufruf gibt.

Ein konkretes Beispiel: das Modul `x date`. Wir haben es in reinem Shell umgesetzt - nicht um das Rad neu zu erfinden, sondern weil wir in langlebigen Logging-Skripten nicht wollen, dass jede Zeile 3ms für einen externen `date`-Aufruf zahlt. `x date` liefert Millisekunden-Präzision in rund 0.1ms von Ende zu Ende, was besonders sparsam ist, wenn es in mehrstufigen Pipeline-Skripten wiederholt aufgerufen wird.

### Arbeitsspeicher: kurzlebige Prozesse vs. langlebige Bewohner

x-cmd lädt Module über `source` nur bei Bedarf, daher bleibt sein Speicherbedarf im Ruhezustand niedrig. Noch wichtiger: Wenn ein Shell-Prozess seine Aufgabe beendet und aussteigt, werden die dynamisch geladenen Bibliotheken und der von ihnen belegte Arbeitsspeicher freigegeben.

Das ist ein grundlegend anderes Paradigma als langlebige JS-/Python-/Go-/Rust-Anwendungen - solche Prozesse laufen oft stundenlang oder sogar tage lang, und der Arbeitsspeicher wächst mit der Zeit stetig an.

Vergleiche [OpenClaw](https://github.com/openclaw/openclaw) mit `x claw`: `x claw` erledigt die Aufgabe, indem es kurzlebige Prozesse zusammensetzt, und vertraut dabei auf dieselben stabilen Mechanismen, die das Betriebssystem ein halbes Jahrhundert lang verfeinert hat - Prozessisolation, Laden auf Abruf und Freigabe des Arbeitsspeichers beim Beenden des Prozesses. Das Wachstum und die Ansammlung von Arbeitsspeicher in langlebigen Prozessen wie OpenClaw - und die daraus folgenden Kaskadenprobleme mit Speicherkomprimierung und Swap-Druck - werden auf dem Weg von `x claw` durch das Design umgangen.

### CPU-intensive Pfade: x pkg fängt den Rest ab

Für CPU-intensive Workloads stützt sich x-cmd auf unser persönlich kuratiertes [x pkg](/de/start/pkg-management.md)-System - ohne root, auf Abruf, jede Binärdatei von uns geprüft. Das gibt x-cmd eine klare Grenze zwischen "im Shell-Paradigma bleiben" und "volle native Leistung".

### Der Stromverbrauch sinkt entsprechend

Fasst man die obigen Punkte zusammen: schnellerer Start, keine unnötigen Prozess-Forks, pro Szenario der schnellste Weg und gründlichere Speicherfreigabe - insgesamt sinkt damit auch der Stromverbrauch.

> Das Obige ist Architektur-Überlegung, keine streng gemessenen Benchmark-Daten. Konkrete Zahlen veröffentlichen wir separat, sobald wir sie haben.

## Git-Bash-Performanceprobleme und Gegenmaßnahmen

Die Subshell-Implementierung von Git Bash hat Effizienzprobleme, was sich besonders auf das Theme-Rendering im [theme-Modul](/de/mod/theme.md) auswirkt. Es wurden Anpassungen vorgenommen, um dieses Problem anzugehen und das Nutzungserlebnis zu sichern.

::::ul
:::li Git Bash aktualisieren
Die Nutzung neuerer Versionen von Git Bash (Bash 5 und höher) kann die Leistung spürbar verbessern, weil neue Funktionen die Abhängigkeit von externen Befehlen verringern.
:::
::::

Das [theme-Modul](/de/mod/theme.md) bietet oh-my-zsh-ähnliche Theme-Funktionen, aber das Theme-Rendering und die Terminal-UI-Darstellung auf Git Bash können auf ressourcenbeschränkten Hardware-Umgebungen weiterhin leicht ruckeln.

Obwohl WSL2 eine bessere Laufzeitumgebung und die Ressourcen-Interoperabilität mit Windows bietet, bleibt eine direkte Laufmöglichkeit für native Systeme entscheidend. Wir werden kontinuierlich Verbesserungen vornehmen, um Git-Bash-Nutzern ein reibungsloseres Erlebnis zu bieten.

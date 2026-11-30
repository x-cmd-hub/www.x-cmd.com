---
url: /de/mod/claude/cookbook-10.md
---

# Claude Code an die chinesische GPU von Moore Threads anbinden - x claude mthreads Konfigurationsleitfaden

## 🤔 Warum `x claude mthreads`?

1.  **🇨🇳 Chinesisch, eigenständig und kontrollierbar**: Die chinesische GPU MTT S5000 bietet Rechenleistung in voller Präzision und eine tief greifende Optimierung von Software und Hardware – du musst dir keine Sorgen mehr um Rechenleistungs-"Engpässe" machen.
2.  **⚡ Hohes Preis-Leistungs-Verhältnis**: 30 Tage kostenlos testen, begrenzt auf 100 Entwickler pro Tag; die Paketpreise danach kosten nur ein Drittel von Claude Pro, dafür gibt es mehr als die dreifache Nutzungsmenge.
3.  **🧠 Programmiermodell**: Das Modell GLM-4.7 steht im Code-Arena-Ranking in der ersten Liga und ist speziell für Code-Szenarien optimiert.
4.  **🔧 Zugang ohne Hürden**: Schluss mit mühsamer Konfiguration – Umgebungsvariablen und Base URL musst du nicht studieren, die Anpassung ist in 10 Sekunden erledigt.

## 🚀 Schnellstart

Du musst keine komplexen Proxys konfigurieren und keine `config`-Dateien manuell bearbeiten – folge einfach diesen Schritten:

### 1️⃣ Moore Threads API Key konfigurieren

Nachdem du den [Moore Threads API Key](https://code.mthreads.com/) erhalten hast, musst du keine komplexen Konfigurationsdateien von Hand ändern. Nutze einfach den interaktiven Befehl von `x-cmd`, um die Umgebung zu initialisieren.

```bash
# mthreads API Key konfigurieren
x mthreads init
```

- **Interaktive Konfiguration**: Das System fordert dich zur Eingabe des soeben erhaltenen API Key auf und lässt dich das zu verwendende KI-Modell festlegen (etwa glm-4.7).

- **Automatisches Speichern**: x-cmd trägt den Schlüssel sicher in globale Umgebungsvariablen ein, damit `x claude` und die mthreads-Module später darauf zugreifen können.

### 2️⃣ Ein Befehl öffnet eine neue Welt

Gib direkt im Terminal ein:

```bash
x claude mt
```

Sobald die Einrichtung abgeschlossen ist, übernimmt es sämtliche Anpassungsarbeiten für dich (einschließlich der Installation der Abhängigkeiten und der Umgebungskonfiguration) und startet direkt die vertraute Claude-Code-Oberfläche.

### 3️⃣ Los geht's mit dem Programmieren!

Jetzt kannst du ihm wie gewohnt Aufträge geben:
*   "Hilf mir, dieses Python-Projekt neu zu strukturieren und die Performance-Engpässe zu optimieren."
*   "Schreib mir anhand der neuesten chinesischen technischen Dokumentation ein Modul."
*   "Analysiere mögliche Probleme in diesem Code und erkläre sie auf Chinesisch."

Du wirst feststellen, dass es nicht nur schnell antwortet, sondern auch dass GLM-4.7 das Verständnis in chinesischen Programmier-Szenarien sehr treffend ist.

## ❓ Häufige Fragen (FAQ)

### ❌ F1: Beeinflusst die Nutzung von x claude mt die ursprüngliche Funktionalität von Claude Code?

Nein. Im Kern ersetzt `x claude mt` die zugrunde liegende Inferenz-Engine (Model Backend). Die kräftigen Agent-Fähigkeiten von Claude Code (Dateien lesen, Testbefehle ausführen, Code durchsuchen) bleiben erhalten – es folgt jetzt nur noch den Anweisungen des Modells GLM-4.7.

### 🔑 F2: Muss ich den API Key bei jeder Verwendung eingeben?

Nein. `x-cmd` verwaltet deine Konfiguration sicher. Nach der ersten Einrichtung genügt es, `x claude mt` einzugeben, um direkt in den Arbeitszustand zu kommen.

### 💪 F3: Ist die Programmierfähigkeit von GLM-4.7 wirklich stark genug?

GLM-4.7 ist ein hocheffizientes Programmiermodell, das Moore Threads gemeinsam mit Silicon Flow tiefgehend optimiert hat, und steht im Code-Arena-Ranking in der ersten Liga. In der Praxis zeigt es starke logische Reasoning-Fähigkeiten bei langen Kontexten. Zusammen mit der Rechenleistung der MTT S5000 in voller Präzision sind sowohl die Antwortgeschwindigkeit als auch die Codequalität abgesichert.

### 🌐 F4: Was ist der Unterschied zu anderen Adaptern für chinesische Modelle (etwa x claude kimi)?

Beide liefern ein gutes Erlebnis mit chinesischen Modellen, die Schwerpunkte liegen aber leicht anders:
- **x claude kimi**: Das Kimi Code Modell hat Vorteile bei ultralangen Kontexten (2 Millionen Wörter) und beim Verstehen chinesischer Dokumente – gut geeignet für große Alt-Codebestände.
- **x claude mt**: Auf der Rechenleistung der chinesischen GPU MTT S5000 liefert GLM-4.7 eine ausgezeichnete Codegenerierungsgeschwindigkeit, und die Preise sind wettbewerbsfähiger – ideal für alle, die auf Preis-Leistung und chinesische Alternativen setzen.

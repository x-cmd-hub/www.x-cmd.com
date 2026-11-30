---
url: /de/mod/claude/cookbook-9.md
---

# Claude Code MCP-Server und Skill-Pakete automatisch konfigurieren - x claude create Komplettanleitung

## ✨ Kernfunktionen: Umgebung in einem Zug einrichten

`x claude cr` konfiguriert die folgenden Kernbausteine automatisch für dich:

- 🔌 **MCP-Server**: Installiert und konfiguriert automatisch die praktisch nützlichsten Model-Context-Protocol-Server.
- 🎯 **Skill-Paket-System**: Installiert praktische Skill-Pakete wie Frontend-Design und Skill-Erstellung vorab, um Claudes professionelle Fähigkeiten zu erweitern.
- 🛠️ **Entwicklungs-Werkzeugkette**: Integriert Chrome DevTools, Code-Analyse-Werkzeuge usw. und ergibt so ein vollständiges Entwicklungsumfeld.

## 🚀 Schnellstart

### 1️⃣ Basisumgebung: mit einem Klick startklar

Führe im Projektverzeichnis den folgenden Befehl aus, um schnell eine Standard-Entwicklungsumgebung aufzusetzen:

```bash
x claude cr
```

Das konfiguriert automatisch:
- 🐙 **GitHub MCP**: Liest direkt Code aus GitHub-Repositories, erstellt PRs und verwaltet Issues im Gespräch.
- 🧠 **Memory MCP**: Gibt Claude ein Langzeitgedächtnis, sodass es deine Projektspezifikationen und Vorlieben behält.
- 💭 **Sequential-thinking MCP**: Aktiviert den „Deep-Thinking“-Modus und macht die Denkschritte der KI bei komplexer Logik gründlicher.
- 📁 **Filesystem MCP**: Liefert sicherere und regelkonformere Fähigkeiten für lokale Dateioperationen.
- 🎨 **Skill-Pakete**: Installiert Werkzeuge für Frontend-Design und Skill-Erstellung vorab, damit die KI den geschäftlichen Kontext besser versteht.

### 2️⃣ Erweiterter Modus: nach Bedarf anpassen

Wenn du Full-Stack-Entwickler bist oder bestimmte Werkzeugketten brauchst, unterstützen wir auch flexiblere Konfigurationen:

*   **Brauchst du Browser-Steuerung?** (Web-Scraping, UI-Tests)
    ```bash
    x claude cr --chrome
    ```
*   **Brauchst du tiefe Code-Analyse?** (Serena-Engine für Refactoring-Vorschläge)
    ```bash
    x claude cr --serena
    ```
*   **Du willst alles?** (Alle verfügbaren Werkzeuge installieren, vollständige Konfiguration aufbauen)
    ```bash
    x claude cr --all
    ```

## ❓ Häufige Fragen (FAQ)

### F1: Wenn ich Claude Code bereits konfiguriert habe, überschreibt der Lauf dann meine Konfiguration?

**Sei beruhigt, das passiert nicht.** `x claude cr` arbeitet mit einer inkrementellen Konfigurationsstrategie. Vorhandene MCP-Server und Werkzeuge erkennt es intelligent und **installiert nur die fehlenden Teile**. Deine eigenen Anpassungen bleiben erhalten.

### F2: Was tun, wenn bei der Installation ein Fehler auftritt?

Meist fehlen schlicht Grundabhängigkeiten wie `npm` oder `python`. `x claude cr` versucht eine automatische Reparatur; schlägt das fehl, prüfe deine Netzwerkverbindung oder deine Berechtigungen. Du kannst Probleme auch über `x claude doctor` diagnostizieren (falls diese Funktion existiert) oder dir die Logs ansehen.

### F3: Wie entferne ich diese Konfigurationen wieder?

`x claude cr` konzentriert sich auf das Installieren. Wenn du einen MCP-Server entfernen möchtest, nutze den MCP-Verwaltungsbefehl von Claude Code:

```bash
x claude mcp remove <server-name>
```

Alternativ räumst du die Konfigurationsdateien manuell auf.

### F4: Was ist Sequential-thinking und wofür ist es gut?

Das ist ein mächtiges MCP-Werkzeug. Es zwingt Claude, in einem verborgenen Block strukturiert logisch zu schlussfolgern, bevor Code ausgegeben wird. **Bei komplexen Refactoring-Aufgaben oder Algorithmus-Problemen senkt das Aktivieren dieser Funktion die Halluzinationsrate der KI deutlich und verbessert die Codequalität.**

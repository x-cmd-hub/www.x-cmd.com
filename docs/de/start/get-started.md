---
url: /de/start/get-started.md
---

# Schnellstart 🚀

Willkommen bei **X-CMD**!
X-CMD ist ein kompaktes, aber mächtiges **Kommandozeilen-Toolset**:

::::ul
:::li 🧩 Eingebaute Module
**Über 100 x-cmd-Funktionsmodule** für Dateiverwaltung, Netzwerktools, Entwicklungsunterstützung und vieles mehr
:::
:::li 📦 Paketmanager
Eingebauter Paketmanager mit **über 500 Werkzeugen**, ganz ohne root-Rechte
:::
:::li ☁️ KI-Unterstützung
Integrierte **Cloud-Dienste und KI-Module** für Ein-Klick-Zugriff auf große Sprachmodelle
:::
::::

## In drei Schritten startklar

:::::ol
::::li Schritt 1 · X-CMD installieren

Führe im Terminal folgenden Befehl aus:

```sh
eval "$(curl https://get.x-cmd.com)"
```

Die Installation erledigt automatisch:
- ✅ Lädt herunter und installiert nach `~/.x-cmd.root`
- ✅ Legt die nötigen Verzeichnisse an
- ✅ Aktualisiert die `rc-Datei` (z. B. `~/.bashrc`), damit der Befehl `x` geladen wird

:::tip Nach der Installation
Nutze den Befehl `x` direkt, zum Beispiel:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 Weitere Installationswege findest du im [Installationsleitfaden](/de/start/.md) und in [x-install Schnellstart](/de/install/get-started.md)
::::

::::li Schritt 2 · Auto-Vervollständigung

X-CMD bringt die Auto-Vervollständigung bereits mit:
- Mit <kbd>Tab</kbd> Befehle und Optionen vervollständigen
- Passt sich automatisch an chinesische und englische Hinweise an
- Die Ressourcen werden mit X-CMD aktualisiert

Vervollständigungsressourcen manuell aktualisieren:

```sh
x advise man update
```
::::

::::li Schritt 3 · Die Kommandozeile beherrschen

**🎨 Terminal aufwerten** Probiere über 130 Prompt-Themes aus:

```sh
x theme use dracula
```

**🌐 Netzwerk testen** Intuitivere `ping`-Ausgabe:

```sh
x ping bing.com
```

**📦 Werkzeuge installieren** Python ganz ohne root installieren:

```sh
x env use python
```

**🤖 KI nutzen** Gemini / OpenAI / DeepSeek / Grok / Ollama und andere LLMs aufrufen:

```sh
# Interaktive Initialisierung
x chat --init

# Anfrage an das LLM senden
@ "Wie richte ich MySQL in Docker persistent ein?"
```
::::
:::::

## Aktualisieren und deinstallieren

::::ul
:::li X-CMD aktualisieren
```sh
x upgrade
```
:::
:::li X-CMD deinstallieren
```sh
x uninstall self
```
:::
::::

## Nächste Schritte

💡 **Mehr entdecken**:

::::ul
:::li [Modul-Suche](/de/mod/.md)
Stöbere durch über 100 Funktionsmodule und kombiniere sie wie Bausteine
:::
:::li [x-cmd Paket-Suche](/de/pkg/.md)
Entdecke über 500 sicherheitsgeprüfte Binärwerkzeuge
:::
:::li [Installationsbefehl-Suche](/de/install/.md)
Eine Sammlung von Installationswegen für Systempaketmanager und Werkzeuge von Drittanbietern
:::
::::

## FAQ

:::details Konflikt mit Carapace {open}

**Konflikt**: Die eingebaute Befehlsvervollständigung von Carapace für `x` überschreibt die eigene Vervollständigung von x-cmd.

**Lösung**: Sorge in `~/.zshrc`, `~/.bashrc` oder `elvish.rc` dafür, dass x-cmd nach carapace geladen wird.

Mehr Infos: `x advise addon -h` und `x advise autoload -h`
:::

:::details Konflikt mit dem Zinit-Plugin {open}

**Konflikt**: Zinit enthält ein Plugin namens `x` zum Entpacken von Dateien, das mit x-cmd kollidiert.

**Lösung**:
1. Deaktiviere das `x`-Plugin von Zinit
2. Benenne das `x`-Plugin von Zinit um
3. Sorge in `~/.zshrc` dafür, dass x-cmd nach `zinit` geladen wird

**Zukunftspläne**: Wir prüfen gerade, ob Nutzer eigene Aliase für x-cmd definieren können, das erfordert aber erheblichen Aufwand und wird Zeit brauchen.
:::

:::details Konflikt mit dem `X`-Befehl von X.org/Xquartz {open}

**Konflikt**: Auf macOS und anderen Dateisystemen, die Groß- und Kleinschreibung nicht unterscheiden, kann der `X`-Befehl von `X.org/Xquartz` über das kleine `x` aufgerufen werden und mit x-cmd kollidieren.

**Auswirkungen**: Meist gering. Die ausführbare Datei von x-cmd heißt `x-cmd`; ohne geladene x-cmd-Umgebung zeigt `X` auf `X.org`. Erst wenn Skripte ausdrücklich das kleine `x` verwenden und die x-cmd-Umgebung geladen ist, kann es passieren, dass x-cmd unerwartet aufgerufen wird.

**Lösung**: Verwende in Skripten den eindeutigeren Befehl `Xquartz`. (`X` ist tatsächlich ein Symlink auf `Xquartz`.)
:::

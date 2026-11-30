---
url: /de/mod/codex/cookbook-1.md
---

# `x codex` - Ohne Hürden Codex nutzen, mit einem Befehl DeepSeek/Kimi/Zhipu anbinden, dein Terminal in einen intelligenten Programmierassistenten verwandeln!

Dieser Leitfaden hilft dir, die wichtigsten Funktionen von x codex in wenigen Minuten zu verstehen und schnell mit OpenAI Codex zu starten - und die starken Fähigkeiten eines intelligenten KI-Programmieragenten zu erleben.

## 1. Ohne Hürden! OpenAI Codex automatisch installieren und starten

::: tip
Du musst Codex nicht manuell installieren
:::

**Du musst Codex nicht manuell installieren**. Wenn du den Befehl `x codex` ausführst, erkennt x-cmd automatisch, ob Codex in der aktuellen Umgebung installiert ist.
Ist das nicht der Fall, lädt x-cmd es automatisch herunter, installiert es und richtet es für dich ein - der gesamte Ablauf verlangt kein manuelles Eingreifen. Du musst Node.js weder selbst bereitstellen noch Abhängigkeiten installieren.

## 2. Modellfreiheit! ChatGPT, DeepSeek, Kimi, Zhipu und weitere KI-Modelle anbinden

### ChatGPT-Modelle anbinden

Codex nutzt standardmäßig Modelle der ChatGPT-Serie (gpt-5-codex, gpt-5 usw.). Um diese Modelle zu verwenden, meldest du dich mit einem ChatGPT-Konto an oder konfigurierst einen API Key.

Anmeldung: Beim ersten Start von `x codex` fordert das System dich automatisch zur Anmeldung auf. Du kannst zwischen den folgenden Wegen wählen:

::::ul
:::li ChatGPT-Konto
Geeignet für Nutzer mit einem ChatGPT Plus oder Team-Abo. Melde dich einfach mit deinem ChatGPT-Konto an, eine zusätzliche Konfiguration ist nicht nötig
:::

:::li API Key
Geeignet für Entwickler und Unternehmen. Die Abrechnung erfolgt nach tatsächlicher Nutzung, dafür gibt es höhere Parallelität und größere Aufrufkontingente
:::
::::

![1](/de/image/mod/codex.1_1.webp)

Nach Abschluss der Anmeldung werden deine Zugangsdaten automatisch verschlüsselt und lokal gespeichert. Bei späteren Nutzungen musst du dich nicht erneut anmelden, das System liest die gespeicherten Zugangsdaten selbst ein.

### DeepSeek/Kimi und andere Modelle anbinden

::: warning Wichtiger Hinweis
Seit Codex v0.80.0+ nutzt Codex die Responses API als einzige Inferenz-Schnittstelle und unterstützt die chat/completions API nicht mehr. Wenn dein Zielmodell die Responses API nicht unterstützt (etwa DeepSeek), nimm eine der folgenden Lösungen:

1. **Version downgraden**: Mit `x env use codex=v0.80.0` auf eine ältere Version zurückgehen
2. **Alternative**: Claude Code mit deinem Zielmodell verwenden

Passende Diskussionen:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

Neben den Modellen der ChatGPT-Serie unterstützt x codex auch andere KI-Modelle als Backend für Codex.

Beispielsweise wechselst du Codex ganz leicht auf das DeepSeek-Modell:
```bash
x deepseek init
x codex ds
```

![2](/de/image/mod/codex.1_2.webp)

Nach der Ausführung dieser Befehle nutzt Codex automatisch das DeepSeek-Modell für Dialog und Programmierhilfe. Ebenso kannst du nach Bedarf auch Kimi, Zhipu und andere Modelle anbinden.

::: info
Für ausführlichere Methoden zur Modellanbindung siehe die entsprechende Dokumentation
:::

Für ausführlichere Methoden zur Modellanbindung siehe die entsprechende Dokumentation:
- [DeepSeek-Modell anbinden](/de/mod/codex/cookbook-2.md)

## 3. KI-Skills erweitern! Codex Agent Skills mit x-cmd verwalten

Codex unterstützt offiziell den Mechanismus der Agent Skills: Dadurch erledigt dein Codex bestimmte komplexe Aufgaben besser - etwa technische Dokumente nach Markenvorgaben zu schreiben, fortgeschrittene Datenanalysen durchzuführen oder Code nach Best Practices zu reviewen. Diese Skills verwaltest du über den Befehl `skill` des Moduls `x codex`. Gängige Anwendungsfälle:

1. Verfügbare Fach-Skills abfragen: Mit `x codex skill ll` bekommst du die Liste der Agent Skills, die die **x-cmd-Plattform und die Community** teilen.
2. Fach-Skills für Claude Code hinzufügen: Wenn du die benötigten Skills kennst, installierst du sie mit `x codex skill use` schnell aus entfernten Repositories oder lokalen Pfaden.

Mehr zum Thema `x codex skill` findest du im folgenden Artikel:
- [x codex skill - Verwaltung professioneller KI-Agent-Skills](/de/mod/codex.md)

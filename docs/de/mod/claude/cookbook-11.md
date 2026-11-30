---
url: /de/mod/claude/cookbook-11.md
---

# Claude Code auf das Gemini 3.0 Modell umstellen - Konfigurationsleitfaden für x claude router

::: warning Wichtiger Hinweis
**claude-code-router funktioniert nicht mehr.** Claude Code hat seine interne Authentifizierungslogik in Version 2.x geändert, claude-code-router wurde darauf aber nicht angepasst. Das letzte Code-Update des Projekts stammt vom 2026-01-06, es sieht danach aus, als würde das Projekt nicht mehr gepflegt.

Details findest du im [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues).
:::

**`x claude router`** bindet [claude-code-router](https://github.com/musistudio/claude-code-router) ein. Damit ist Claude Code nicht mehr auf die Modelle von Anthropic beschränkt, sondern kann sich mit Gemini 3.0 verbinden.

## Schritt 1: Gemini API Key holen

Um Gemini 3.0 auszuprobieren, brauchst du zuerst einen Key:

1.  Besuche die [Google AI Studio Plattform](https://aistudio.google.com/app/api-keys) und melde dich mit deinem Google-Konto an.
2.  Klicke auf **"Get API key"**, um einen Key zu erstellen.
    *   *Google bietet für die Gemini-Serie eine kostenlose Stufe an, die den Coding-Bedararf der meisten persönlichen Entwickler abdeckt.*
    *   *Aktuell gibt es im Gemini API keine kostenlose Stufe für gemini-3-pro-preview. Du musst dein Google-Konto auf ein bezahltes Konto hochstufen, um Gemini 3.0 weiterhin nutzen zu können.*

## Schritt 2: Routing-Strategie konfigurieren

Nachdem du den API Key hast, gehst du so vor, um die Konfiguration abzuschließen.

```bash
# 1. Gemini API Key konfigurieren
x gemini init
# Du kannst den API Key von Gemini auch über x-cmd konfigurieren -> x gemini --cfg apikey="<your_api>"

# 2. Konfiguriere claude code für das Gemini 3.0 Modell
x claude router setup --gemini gemini-3-pro-preview
```

## Schritt 3: Claude Code starten!

Alles ist bereit, jetzt ist es an der Zeit, die "stärkste der Welt" zu erleben.

```bash
# Start! Lass Gemini 3.0 offiziell dein Claude Code übernehmen
x claude router code
```

---
url: /de/mod/ask.md
---
# x ask

Eine Anfrage an die KI senden und eine Antwort erhalten.



Funktionen:
- Filtert überflüssige Erklärungen und Denkprozesse heraus und gibt nur das saubere Ergebnis aus
- Unterstützt Code-Generierung, Textverarbeitung, Fragen und Antworten und mehr


::: tip Best Practices:
1. Formuliere die Anfrage präzise, um direkte Ergebnisse zu erhalten
2. Gib bei Codeanfragen die Programmiersprache an
3. Gibt bei Fehlern einen Exit-Code ungleich null zurück, skriptfreundlich
:::


## Beispiele

Beispiel: die KI um eine Erklärung bitten

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

Beispiel: Python-Code erzeugen

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

Beispiel: eine Conventional-Commits-Nachricht erzeugen

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

Beispiel: Text übersetzen, nur die Übersetzung ausgeben

```sh
x ask "Translate 'hello world' into French, output translation only"
```

Beispiel: langen Text in Stichpunkte zusammenfassen

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## Verwendung

```sh
x ask
```
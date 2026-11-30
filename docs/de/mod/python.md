---
url: /de/mod/python.md
---
# x python

Erweiterter python-Befehl


::: info Erweitert die Optionen von 'python'.
Weitere Informationen finden Sie auf der Website https://docs.python.org/ .

Weitere Informationen erhalten Sie mit `x python --help`.
:::

## Einführung



Das Python-Modul hat es sich zum Ziel gesetzt, die Nutzungserfahrung von Python-Nutzern in der Kommandozeile zu verbessern.



## Bestmögliche Konsistenz



Wir bemühen uns um Konsistenz mit dem Python-Befehl. Durch Erweiterungen kann es dennoch zu Abweichungen kommen, zum Beispiel:


1. `x python me:hi.py`: Das Python-Modul versucht, die Datei vor der Ausführung vom Hub in das lokale Verzeichnis herunterzuladen.
2. Wegen der Erweiterung unter Punkt 1 kannst du die Datei `me:hi.py` im aktuellen Ordner nur ausführen, wenn du `./` voranstellst: `x python ./me:hi.py`.
3. Wir halten es für äußerst selten, dass Verzeichnisnamen ":" enthalten, und haben die Funktion deshalb so entworfen.



## GPT-Funktionen hinzufügen



Wenn du wissen willst, wie du eine bestimmte Funktion mit dem Python-Befehl umsetzt, kannst du "co" (copilot, abgekürzt als `,`) verwenden. Zum Beispiel liefert `x python , Wie richte ich einen HTTP-Server ein, der alle Inhalte in $HOME bereitstellt?` das Ergebnis `python -m http.server --directory "$HOME"`.



Wenn du den passenden Code nachschlagen willst, kannst du "coco" (code copilot, abgekürzt als `,,`) verwenden:


1. `x python ,, Packe die Dateinamen im Verzeichnis $HOME in ein dict`.
2. Wir verwenden den lokalen Python-Interpreter zum Linten, um die Richtigkeit der Syntax zu prüfen. Gibt es Probleme, können Nutzer das Problem und den Code zusammenpacken und an GPT zurückschicken, um die Frage erneut zu stellen.

## Verwendung

```sh
x python <#1> <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Python-Skript |
| `#n` | Erweitert Unterbefehle oder Optionen von `python` |

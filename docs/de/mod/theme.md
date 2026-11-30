---
url: /de/mod/theme.md
---
# x theme

Kommandozeilen-Prompt-Theme verwenden und den Anzeigestil aller x-bezogenen interaktiven Komponenten global verwalten.

Um weitere Themes online anzusehen, besuchen Sie bitte https://x-cmd.com/theme/


::: tip
Die Variable `___X_CMD_THEME_RELOAD_DISABLE` steuert, ob das Theme geladen wird
:::


## Beispiele

Theme-Vorschau-Client öffnen, um ein Theme auszuwählen

```sh
x theme
```

Die aktuell verwendeten Theme-Einstellungen anzeigen.

```sh
x theme current
```

'robby'-Theme als Prompt-Theme verwenden und festlegen

```sh
x theme use robby
```

Versuchen, im aktuellen Theme Festival-Emoji zu verwenden

```sh
x theme feature try emoji -t festival
```

Globale Theme-Funktion so festlegen, dass transiente Funktionen standardmäßig aktiviert sind

```sh
x theme feature use transient_enable always
```

Globale Theme-Funktion so festlegen, dass transiente Funktionen standardmäßig deaktiviert sind

```sh
x theme feature use transient_enable never
```
## Einführung



Das `theme`-Modul verwaltet den Anzeigestil aller `x`-Widgets global. Ähnlich wie x-cmd selbst ist `theme` mit ash, dash, bash und zsh kompatibel.



Die in `theme` gesetzten Themes wirken nicht nur auf die Anzeige der Eingabeaufforderung, sondern auch auf die Farbgebung der interaktiven Widgets von x-cmd. So passt sich etwa die Farbgebung des häufig genutzten Tabellen-Widgets von x-cmd an, wenn sich die Theme-Farbe von `theme` ändert.



Für die Verbesserung der Kommandozeilen-Anzeige gibt es bereits viele gute Lösungen, etwa oh-my-zsh, oh-my-bash und zinit.



Bei der Umsetzung des `theme`-Moduls wollen wir den genannten Vorreitern bei den Funktionen nachkommen, uns interessiert aber vor allem, wie das `theme`-Modul die Umgebung erkennt, um entsprechend anzupassen und das beste Nutzungserlebnis zu bieten.



In Bezug auf die Performance haben wir bereits Effizienzprobleme beim Einsatz von **MSYS** unter Windows (etwa git-for-windows) festgestellt und entsprechende Anpassungen vorgenommen.



## Versuche bei der Umgebungserkennung und -anpassung


1. Automatischer Zeilenumbruch bei langen Pfaden - Wenn der anzuzeigende aktuelle Pfad sehr lang ist, bricht die Prompt automatisch in mehrere Zeilen um, damit die Sichtbarkeit und der Komfort beim Eingeben von Befehlen erhalten bleiben.
2. Erkennen, ob es vscode, gnome (das Systemterminal mit dem dunkelroten Standardhintergrund unter Ubuntu) oder apple terminal ist, und das Kommandozeilen-Thema entsprechend anpassen.
3. Mit htag (host tag) kennzeichnen, ob der lokale Server in der Produktions- oder in der Entwicklungsumgebung läuft. Details dazu findest du unter `x htag --help`; wichtige Produktionsumgebungen werden zusätzlich angemeldet.
4. Erkennen, ob das Terminal 8 Farben, 256 Farben oder True Color unterstützt, und die Farben automatisch anpassen.
5. Informationen je nach Art des Projektordners ein- oder ausblenden (git? node? python?).



## Themes und `l`



Die oben genannten Funktionen zur Umgebungserkennung bietet nicht jedes aktuelle Theme-Schema. Das vollständigste Standard-Theme, das diese Funktionen derzeit liefert, ist `l`.



Für das Design der offiziellen `l`-Theme-Reihe lautet die Prioritätenliste:
1. Kommandointeraktions-Erlebnis (dabei helfen, schnell die richtigen Befehle einzugeben und Ergebnisse sowie den Abschlussstatus klar zu erkennen).
2. Überlebensfähigkeit in den verschiedenen Standard-Terminals (mit den 8 Systemfarben entworfen, um die Wirkung zu vereinfachen und die Auswirkungen auf die Systemperformance zu verringern).
3. Komfort bei langfristiger Nutzung hat Vorrang vor visuellen Effekten.



## Eigene Themes



An die Konfigurierbarkeit haben wir gedacht, aber da wir noch dabei sind zu beobachten und nachzubessern, empfehlen wir, zunächst die mitgelieferten Themes zu verwenden. Für Nutzer, die ihr Theme anpassen wollen, bieten wir drei technische Optionen:
1. Anpassung des Farbschemas eines Themes über Umgebungsvariablen.
2. Anpassung der Widget-Darstellung, indem bestimmte Funktionen auf Basis eines Themes neu implementiert werden.
3. Theme-Funktionen neu definieren und ein eigenes Theme schreiben, wobei die offiziellen Theme-Widget-Funktionen wiederverwendet werden können.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x theme ls](/de/mod/theme/ls.md) | Alle Themes auflisten |
| [x theme use](/de/mod/theme/use.md) | Das Kommandozeilen-Prompt-Theme global verwenden |
| [x theme unuse](/de/mod/theme/unuse.md) | Theme deaktivieren |
| [x theme try](/de/mod/theme/try.md) | Theme in der aktuellen Sitzung ausprobieren |
| [x theme untry](/de/mod/theme/untry.md) | Die im Befehl 'try' festgelegte Theme-Einstellung aufheben |
| [x theme update](/de/mod/theme/update.md) | Theme-Ressourcenpaket aktualisieren |
| [x theme font](/de/mod/theme/font.md) | Das Font-Modul verwenden, um Schriften herunterzuladen |
| [x theme current](/de/mod/theme/current.md) | Das aktuell verwendete Prompt-Theme anzeigen |
| [x theme feature](/de/mod/theme/feature.md) | Funktionen des aktuellen Themes verwalten |
| [x theme statusline](/de/mod/theme/statusline.md) | Statusleisten-Komponente für Claude Code verwalten |

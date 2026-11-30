---
url: /de/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - Terminalerlebnis verbessern

## Emojis zur Kommandozeilen-Eingabeaufforderung hinzufügen

Das Modul `x theme` erlaubt dir, verschiedene `emojis` in die Kommandozeilen-Eingabeaufforderung einzufügen und macht dein Terminal damit persönlicher und amüsanter.

Zum Beispiel ein Daumen-hoch-Emoji (👍) in die Eingabeaufforderung der aktuellen Sitzung setzen oder das Wetter des heutigen Tages in Zhongshan anzeigen:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/de/image/mod/theme.2_1.webp)

Wenn du bestimmte `emojis` global zur Kommandozeilen-Eingabeaufforderung hinzufügen willst, genügt ein ähnlicher Befehl:

```sh
x theme feature use emoji 👍
```

## Symbole in der Kommandozeilen-Eingabeaufforderung anpassen

Das Modul `x theme` bietet eine Funktion, um die Symbole in der Kommandozeilen-Eingabeaufforderung zu ändern. Wenn dich bestimmte Kulturen oder Symbole interessieren und du im Prompt bestimmte kulturelle Zeichen anzeigen möchtest, probiere die folgenden Befehle aus.

Zum Beispiel kannst du das Symbol der Eingabeaufforderung in der aktuellen Sitzung auf Zeichen der daoistischen Kultur oder der ägyptischen Kultur umstellen:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/de/image/mod/theme.2_2.webp)

## Die transient-Funktion nutzen

Damit du dich bei der Arbeit im Terminal mehr auf die aktuelle Aktion konzentrieren kannst und nicht von überflüssigen Informationen abgelenkt wirst, liefert das Modul `x theme` zusätzlich eine mächtige Funktion – `transient`.

Nach dem Aktivieren von transient wird der Inhalt der alten Eingabeaufforderung bei jedem ausgeführten Befehl automatisch gelöscht, wodurch weniger irrelevante Informationen angezeigt werden.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/de/image/mod/theme.2_3.webp)

---
[Mehr] Wenn du mehr über das Theme-Modul erfahren möchtest, besuche die offizielle x-cmd-Webseite - x-cmd.com/mod/theme

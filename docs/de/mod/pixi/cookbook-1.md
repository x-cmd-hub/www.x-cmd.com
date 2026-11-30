---
url: /de/mod/pixi/cookbook-1.md
---

# x pixi - Pixi, das plattformübergreifende Paketverwaltungstool, mühelos beherrschen

Für Kommandozeilen-Enthusiasten, die Effizienz und plattformübergreifende Konsistenz suchen, ist `pixi` ein ausgezeichnetes Werkzeug auf Basis des mächtigen conda-Ökosystems. Das Modul `x pixi` geht einen Schritt weiter und soll dir ein reibungsloseres, intelligenteres `pixi`-Erlebnis liefern. Es übernimmt nicht nur Installation und Aktivierung von `pixi`, sondern optimiert auch das Download-Erlebnis für Nutzer in China und führt praktische Befehle wie `la` und `use` ein – Paketverwaltung und Umgebungskonfiguration werden dadurch so einfach wie nie zuvor.

<Terminal demo="/mod/pixi.en.json" size="large" />

## Zum ersten Mal ausführen? `x pixi` übernimmt alles für dich!

Vergiss mühsame Installationsschritte! Wenn du zum ersten Mal `x pixi`-Befehle ausführst, erkennt das Modul automatisch deine Umgebung. Ist `pixi` noch nicht installiert, so lädt `x pixi` es herunter, installiert es und aktiviert es für dich. Für Nutzer in China wählt es zudem automatisch die schnellere Codeberg-Spiegelquelle und erspart dir die Wartezeit beim Download.

::: tip
Wenn du zunächst nur die Welt von `pixi` erkunden willst, starte direkt mit `x pixi` die interaktive Oberfläche
:::

Wenn du zunächst nur die Welt von `pixi` erkunden willst, führe einfach aus:

```sh
x pixi
```

Damit startet eine interaktive Oberfläche (auf Basis von `fzf`), in der du:

1.  **unscharf suchen** kannst in der riesigen Menge an Paketen, die `pixi` unterstützt.
2.  **in Echtzeit eine Vorschau** der Paketdetails siehst.
3.  **schnell den nächsten Schritt auswählen** kannst, etwa Details ansehen, vorübergehend ausführen, global installieren und mehr.

**(Abbildung: Die von `x pixi` gestartete interaktive fzf-Suche mit Vorschau)**

Dieser interaktive Browser ist ein hervorragender Einstieg, um neue Werkzeuge zu entdecken und Einzelheiten über Pakete zu lernen.

## Paketverwaltung: `use` und `unuse`

`x pixi` führt die x-cmd-artigen Befehle `use` und `unuse` ein, mit denen du global über `pixi` installierte Softwarepakete intuitiver verwaltest (diese Pakete liegen gewöhnlich im Verzeichnis `~/.pixi/bin`).

**Werkzeuge installieren:**

Du möchtest die Shell `fish` in deiner Benutzerumgebung installieren? Einfach:

```sh
x pixi use fish
```

Das entspricht dem Aufruf von `pixi global install fish`. Du kannst auch mehrere Pakete auf einmal installieren:

```sh
x pixi use fish jq  # fish und jq gleichzeitig installieren
```

**Installierte Werkzeuge ansehen:**

Du möchtest sehen, welche `pixi`-Pakete du global installiert hast?

```sh
x pixi use ls
```

Damit werden alle global installierten Pakete samt ihren Abhängigkeiten aufgelistet, das entspricht `pixi global ls`.

**Werkzeuge deinstallieren:**

Brauchst du `fish` nicht mehr?

```sh
x pixi unuse fish
```

Oder benutze den Unterbefehl `use rm`:

```sh
x pixi use rm fish
```

Beide Wege sind gleichbedeutend mit `pixi global uninstall fish` und entfernen das Paket aus deiner globalen Umgebung.

## Aktivierungssteuerung der Umgebung: `--activate` und `--deactivate`

`x pixi` führt standardmäßig nach der Installation eine "Aktivierung" durch, das heißt, es hängt das `bin`-Verzeichnis von `pixi` (in der Regel `~/.pixi/bin`) an deine PATH-Umgebungsvariable an. So kannst du über `pixi global install` installierte Befehle von überall aus direkt ausführen.

::: warning
Wenn du nicht mehr willst, dass neue Terminalfenster automatisch die `pixi`-Umgebung laden (etwa um mögliche Befehlskonflikte zu vermeiden), kannst du den folgenden Befehl verwenden
:::

Wenn neue Terminalfenster die `pixi`-Umgebung nicht mehr automatisch laden sollen (etwa um mögliche Befehlskonflikte zu vermeiden), verwende:

```sh
x pixi --deactivate
```

Nach der Ausführung enthalten neu gestartete Shells den Pfad von `pixi` nicht mehr, und global installierte `pixi`-Werkzeuge lassen sich nicht mehr direkt ausführen.

Wieder aktivieren? Führe `x pixi --activate` aus.

`x pixi` verbindet die starken Funktionen von `pixi` mit der x-cmd-Philosophie der Bequemlichkeit und bietet so eine reibungslose, effiziente und anwenderfreundliche Lösung für die Paketverwaltung. Ob du neu bei `pixi` bist oder deinen bestehenden Workflow optimieren willst: `x pixi` ist einen Versuch wert.

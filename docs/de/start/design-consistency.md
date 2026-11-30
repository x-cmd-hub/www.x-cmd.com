---
url: /de/start/design-consistency.md
---

# x-cmd-Philosophie -- Bestmöglich konsistent

Die Komplexität von Kommandozeilen rührt daher, dass sich in 40 Jahren Benennungs- und Interaktionskonflikte angesammelt haben. Stell dir vor, jede Anwendung in einem Betriebssystem hätte eine eigene Art, sich zu schließen. x-cmd versucht, dieses Problem zu mildern, und bietet Nutzern einen sanften Migrations- und Erkundungspfad.

## Konzepte und Verhaltensweisen, die in x-cmd eingeführt und stark genutzt werden

::::ul
:::li use/try-Terminologie
In den x-cmd-Modulen werden die Begriffe `use` und `try` bewusst wiederverwendet:

- `use`: Wirkt global
- `try`: Wirkt nur in der aktuellen Shell-Sitzung

Beispiel:
```bash
# jq in allen x-cmd-Shell-Sitzungen direkt verwenden
x env use jq

# jq nur in der aktuellen Sitzung verwenden, ohne andere Sitzungen zu beeinflussen
x env try jq
```
:::
:::li Anwendungsszenarien
Neben den Modulen env/pkg verwenden auch die folgenden Module diese Konzepte:

| Kategorie | Modul |
|----------|--------|
| Theme-Verwaltung | [`x theme`](/de/mod/theme.md), [`x starship`](/de/mod/starship.md), [`x ohmyposh`](/de/mod/ohmyposh.md) |
| Paketverwaltung | [`x pixi`](/de/mod/pixi.md) ([`x pixi use <pkg>`](/de/mod/pixi.md)), [`x asdf`](/de/mod/asdf.md) ([`x asdf use <pkg>`](/de/mod/asdf.md)), [`x cosmo`](/de/mod/cosmo.md) ([`x cosmo use <pkg>`](/de/mod/cosmo.md)) |
:::
::::
:::li Warum nicht install/setup?
Bewusst vermeiden wir Begriffe wie `install`, `setup` oder sogar `global`. Diese werden häufig verwendet, aber von verschiedenen Befehlen unterschiedlich ausgelegt, was zu deutlichen Abweichungen führt.

x-cmd versucht (mit Mühe), den Begriff "Installation" in der technischen Dokumentation zu vermeiden, und weitet ihn stattdessen auf das tatsächliche Verhalten aus (etwa Herunterladen, Anwenden, Binärpfade in PATH laden), um den Unterschied klar zu zeigen - wie x-cmd den Einfluss von Software auf Umgebung und System im Vergleich zu herkömmlichen Verhalten sorgfältig vermeidet oder verringert.
:::
:::li `-h` und `--help`
Das Verhalten der Parameter `-h` und `--help` wurde erst in den letzten zwei Jahren vollständig festgelegt:

1. Sie sind Subbefehle, sehen aber wie Parameter aus (beginnen mit `-`)
2. Geben 0 zurück, nicht 1, 64 oder andere Codes
3. Heben die Ausgabe in TTY hervor; ansonsten reiner Text
4. JSON- und YAML-Formate werden künftig auf Wunsch angeboten

Dieser Subbefehl liefert die übliche Hilfedokumentation, meist mit tldr-Beispielen und Parameterbeschreibungen. Jede Parameterbeschreibung belegt normalerweise eine Zeile; erscheint eine zweite Zeile, ist das eine Zusatzinformation, wobei die zweite und die folgenden Zeilen grau dargestellt werden.
:::
::::

:::details Zielgruppen der Hilfedokumentation {open}
Die Hilfedokumentation erklärt nicht übermäßig für menschliche Nutzer und Anfänger:

1. Für Nutzer, die bereits vertraut sind, ein Grundmodell im Kopf haben und beim Erkunden neuer Nutzungsweisen vorhandenes Wissen übertragen können
2. Für LLMs. Der LLM-Agent von x-cmd sammelt diese Informationen ein, um die Befehlsnutzung zutreffend zu verstehen, die nötigen Inhalte für die Nutzer bereitzustellen und schließlich korrekte Befehle zu erzeugen
:::

## Verhalten bei SIGINT-Unterbrechung

::::ul
:::li Gibt bei Unterbrechung 130 zurück
Wenn der Nutzer Ctrl+C drückt oder ein Prozess durch SIGINT unterbrochen wird, ist der Exit-Code der Funktion einheitlich 130.
:::
:::li Abfangen von Unterbrechungen und Schutz des Szenarios
Wenn ein Programm den Exit-Code 130 abfängt (etwa für Rollback-Vorgänge), stellt x-cmd sicher, dass diese Abfangverhalten verfügbar sind. Insofern wurde das Standardverhalten des interaktiven Modus von Zsh geändert, um konsistent mit den anderen POSIX-Shells zu sein.
:::
::::

## Parameterfehler

1. Gibt 64 zurück, wenn das Parameterformat falsch ist
2. Manche Parameter sind abhängig vom aktuellen Zustand falsch, klassifiziert meist als 1 oder andere Rückgabewerte; in manchen Fällen wird jedoch 64 zurückgegeben, wenn der Nutzer davon ausgeht, ungültige Parameter im Wissen um den aktuellen Zustand geliefert zu haben

## Modulkonfiguration: `--cfg`-Subbefehl

Ein neu vereinheitlichtes Verhalten: In konfigurierbaren Modulen wird die Konfiguration einheitlich über den `--cfg`-Subbefehl geöffnet.

Zuvor gab es auch `--init`- und `init`-Subbefehle, aber der Begriff `init` ist zu häufig und kann mit Subbefehlen nativer Befehle kollidieren.

`cfg` ist ein sorgfältig gewählter Begriff, meist eine Abkürzung von `config` (üblicherweise zu `conf` abgekürzt), dazu das `--`-Präfix - das verringert mögliche Konflikte.

## TTY- und Nicht-TTY-Verhalten

1. In TTY-Umgebungen wird nach Möglichkeit eine grafische Anwendung geöffnet oder farbige Ausgabe erzeugt

## fz-Subbefehl

Wir nutzen fzf sehr gern, um für Module informationsintensive Anwendungen zu schreiben. Allerdings zieht x-cmd zuerst besonders strenge Umgebungen in Betracht (Umgebungen, in denen fzf nicht einsetzbar ist).

Deshalb bleibt eine in awk geschriebene TUI in den entsprechenden Modulen erhalten und wird weiterentwickelt, teils sogar als Standardanwendung gesetzt. Wer die mit fzf geschriebenen Anwendungen öffnen möchte, nutzt einheitlich den `fz`-Subbefehl:

```bash
x ccal fz  # x ccal
```

## ls-Subbefehl

Nach dem Prinzip, dass `ls` eine Abkürzung für `list` ist, gibt es in den meisten Modulen einen Subbefehl wie `ls` zum Abfragen von Informationen.

Im Allgemeinen werden die von `ls` verarbeiteten Daten in Tabellenform geliefert; eine Tabellen-TUI-Anwendung wird geöffnet, sodass Nutzer sie leicht ansehen und bedienen können.

Für Nicht-TTY-Szenarien liefert `ls` TSV, eine Datenstruktur, die für die Verarbeitung mit awk sehr bequem ist. Zusätzlich werden meist die Formate `--json` oder `--yml` angeboten.

## Das Paar setup / tdown

Für die paarweise Bedeutung von "eine Umgebung herstellen" und "sie wieder abbauen" verwendet x-cmd einheitlich das Paar `setup` / `tdown`:

- `setup`: die Umgebung vorbereiten (Konfiguration schreiben, PATH ergänzen, Zustand initialisieren usw.)
- `tdown`: Kurzform von `teardown` - wir finden, dass Aussprache und Buchstabenfolge von `tdown` am ehesten zu `teardown` selbst passen, daher haben wir es zur Konvention gemacht

Warum nicht bei den gebräuchlicheren Paaren `install` / `uninstall` oder `setup` / `cleanup` bleiben:

- `install` / `uninstall` bringen die starke Konnotation einer Installation auf Systemebene mit sich, was nicht zu x-cmds tatsächlichem Verhalten "on demand holen, in der aktuellen Sitzung nutzen" passt
- `tdown` bildet `teardown` direkt ab und vermeidet das Unbehagen, das Negationspräfixe im `un-`-Stil mit sich bringen können
- `tdown` liest sich natürlich - `t` für "tear", `down` für "down" - und bleibt so nah am Originalwort

Beispiel:

```bash
x agent setup
x agent tdown
```

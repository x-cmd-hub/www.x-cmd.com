---
url: /de/start/faq.md
---

# Häufige Fragen zu X-CMD

## Q0: Warum [1min](/de/1min/.md) Shell statt höherer Sprachen nutzt

Bevor ich mich für Shell und AWK entschied, hatte ich ähnliche Lösungen in TypeScript, Go, Rust und C umgesetzt. Die wichtigsten Gründe waren:

::::ul
:::li Breite Verfügbarkeit
Shell und AWK gibt es auf den meisten Server-Systemen, beim Download ist keine zusätzliche Laufzeitumgebung nötig
:::

:::li Starke Klebefähigkeit
Shell hat hervorragende Fähigkeiten zur Interaktion mit dem System und eignet sich zum Wrappen und Erweitern
:::

:::li Schneller Start
Die Startzeit von Shell ist extrem kurz, was den Overhead durch das Wrappen minimiert
:::
::::

In den vergangenen drei Jahren gab es viele detaillierte Überlegungen. Beispielsweise haben POSIX Shell und AWK zahlreiche Einschränkungen und Probleme bei der Ausführungseffizienz; unterwegs wurden einige Abwägungen und Umwege gemacht. Die technischen Details der Entwicklung schreibe ich später in einem eigenen Artikel auf.

## Q1: Konflikte und Überschreibungen mit ähnlicher Software

> **Originalfrage**: Ich konfiguriere in .zshrc das ohmyzsh + starship Theme zusammen mit einigen Plugins und vielen Einstellungen. Hat x-cmd dann Vorrang vor meinen Einstellungen?

x-cmd ist so ausgelegt, dass es üblichen Konflikten bei Variablen und Funktionen möglichst aus dem Weg geht.

nvm als Beispiel:
- Nachdem du nvm und danach x-cmd installiert hast, funktioniert nvm weiterhin
- Wenn du node auch über `x-cmd env` installierst, hängt es von der Ladereihenfolge in bashrc/zshrc ab, welches zum Einsatz kommt — **die spätere überschreibt die frühere**

Ebenso gilt: Wenn du ohmyzsh-Themes und x-cmd-Themes zusammen nutzt, überschreibt das später geladene das früher geladene. Das Abschalten der x-cmd-Themes wirkt sich in der Regel nicht auf die ohmyzsh-Themes aus. Wenn du Fehler findest, melde sie bitte auf [GitHub Issues](https://github.com/x-cmd/x-cmd/issues).

## Q2: x-cmds Einfluss auf die Umgebung

::::ul
:::li Design-Philosophie
Leicht, schnell, transparent und wenig eingreifend
:::

:::li Ladeweise
Fügt bashrc/zshrc nur eine Zeile Ladecode mit x-cmd-Sonderkommentar hinzu, die du jederzeit manuell auskommentieren kannst, wenn du x-cmd nicht laden möchtest
:::

:::li Speicherort
Alle Caches, Pakete und Installationsverzeichnisse liegen unter `$HOME/.x-cmd.root`
:::
::::

Ich stelle mir x-cmd wie ein AK47 vor: einfaches Design, hohe Zuverlässigkeit, starke Feuerkraft, **einsetzbar in rauen Umgebungen** (läuft auf dem ash von alpine und dem dash von debian, mit weitgehend gleicher Nutzererfahrung).

**Der Unterschied ist, dass x-cmd zusätzlich Beschwörungsfähigkeiten hat**: pkg bringt Binärsoftware und die Ökosysteme anderer Skriptsprachen dazu, und der auf curl basierende webclient ruft ganz leicht Cloud-/AI-Dienste auf.

## Q3: x-cmds Einfluss auf die Startgeschwindigkeit der Shell

**x-cmd hat beim Start erhebliche Optimierungen vorgenommen**:

::::ul
:::li Ladezeit
Am Beispiel eines MacBook M1:
- bash lädt in etwa 50ms
- zsh lädt in etwa 120ms (die Hälfte davon geht für das Laden von bash-completion/zsh-completion drauf)
:::

:::li Künftige Optimierung
Beide Frameworks werden vollständig durch das advise-Framework von x-cmd ersetzt, mit einem Designziel von unter 50ms
:::

:::li Extreme Leistung
Wenn x-cmd als Shell-Bibliothek eingebunden wird, beträgt die Ladezeit auf einem MacBook M1 etwa 13ms. Geplant sind weitere 10ms für das Laden von advise, sodass der Ladevorgang innerhalb von 25ms abgeschlossen ist
:::
::::

Das leistet bereits mehr als viele Frameworks (asdf/nvm/pyenv + oh-my-zsh), braucht aber weniger Ladezeit.

## Q4: Kann x-cmd angepasst und erweitert werden

Ja, und das ist das wichtigste Ziel.

### Für Shell-Nutzer

1. Definiere einfach eine Funktion `___x_cmd_<name>`, dann kannst du sie über `x <name>` verwenden
2. Es gibt viele Bereiche, die noch weiter zu erkunden sind: schnelle eigene Vervollständigungen (betrifft die Verfeinerung des advise-Moduls), KI-Prompts (Vereinheitlichung der Schnittstelle), help-Generierung
3. Bessere Spezifikationen folgen später

### Für Python/Node/Perl/Ruby-Nutzer

1. Als professionelles Entwicklungsteam für POSIX Shell empfehlen wir, nicht mit POSIX Shell zu entwickeln — es gibt zu viele Kompatibilitätsfragen zu bedenken
2. In den meisten Fällen entwickelst du mit python/node/perl/ruby; diese Sprachen sind standardisiert und haben universelle Paketmanager. Deployment-Fragen lösen x-cmd pkg und mod
3. Nachdem du das Skript geschrieben hast, genügt es, in jeder Umgebung mit installiertem x-cmd `x <script path>` auszuführen, und x-cmd löst die Abhängigkeiten automatisch auf und führt es aus

## Q5: Konfigurations-Synchronisierung und -Export

> **Originalfrage**: Gibt es für die Theme- und env-Module eine Funktion zur Konfigurations-Synchronisierung, -Migration oder -Export? Konfiguration über mehrere Plattformen hinweg

Das hub-Modul und der hub-Dienst werden bald veröffentlicht, um dieses Problem zu lösen, und übernehmen das Hoch- und Herunterladen der Konfigurationsdateien. Der vorsichtige Ansatz liegt nicht an der Umsetzung der Funktion, sondern daran, dass Datenschutz sowie die Verschlüsselung und Sicherung wichtiger Daten sorgfältig abgewogen werden müssen.

Man spürt die Erwartungen, die an uns gestellt werden, braucht aber Zeit, um vorsichtig vorzugehen — neue Funktionen sollen keine Kompatibilitätsprobleme verursachen.

## Q6: [pkg](/de/pkg/.md), [mod](/de/mod/.md) und Funktionsverbesserungen

> **Originalfrage**: Werkzeug-Apps wurden ausgebaut, aber bevorzugen Nutzer, die ab Werk einsatzbereit bzw. mit möglichst wenig Konfiguration auskommen, eher devutils oder visuell ansprechendere Apps?

::::ul
:::li Harmonisches Nebeneinander
x-cmd schließt kein bestehendes Werkzeug aus und strebt ein friedliches Nebeneinander mit bestehenden Werkzeugen an, auch wenn sich die Funktionalität überschneidet
:::

:::li Allgemeine Szenarien
Die Designziele richten sich auf allgemeine Szenarien: nutzbar in lokalen Entwicklungsumgebungen und von Operations-Engineern auf fremden Servern — mit äußerst geringer Eingriffstiefe
:::

:::li UI-Design
Angestrebt werden einfache, aber effiziente Bausteine, die Lösungen in verschiedenen Bereichen mit denselben Interaktionsmustern liefern. Operationen, Benennung und Interaktion von gh, gt und gl werden so einheitlich wie möglich gehalten
:::

:::li Ausrichtung auf professionelle Nutzer
Das Design zielt letztlich auf professionelle Nutzer. Einsteiger sind ein Übergangszustand; wer die Werkzeuge häufig nutzt, wird unweigerlich zum professionellen Nutzer. Es wurden viele Überlegungen angestellt, um Einsteigern die Nutzung zu erleichtern, und viele Befehle funktionieren direkt out of the box
:::

:::li Occams Rasiermesser
Keine zusätzlichen Entitäten über das Notwendige hinaus. Wir führen keine Übergangskonzepte nur ein, um die Lernkurve zu senken; diese überflüssigen Konzepte steigern die Komplexität, wenn Nutzer den professionellen Stand erreichen. Nutzer sollen schneller zurechtkommen durch Vorführungen, tldr, konkrete Beispiele und Szenarien
:::
::::

Dass KI aufkommt, bestätigt mir, dass es richtig ist, professionelle Präzision und Einfachheit beizubehalten — die KI selbst kann den Nutzern ausreichend Orientierung geben.

## Q7: [Anforderungen an die Shortcut-Konfiguration](/de/mod/.md)

1. Nutzer können die fzf-Installation von x-cmd mit `x fzf` anstoßen oder fzf mit eigenen Mitteln installieren und es so verwenden, wie es auf der offiziellen Website empfohlen wird
2. x-cmd will Nutzern mehr bequeme Möglichkeiten bieten und dabei die sonstigen Kosten dieser Möglichkeiten möglichst gering halten

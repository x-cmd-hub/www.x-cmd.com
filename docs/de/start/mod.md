---
url: /de/start/mod.md
---

# Module in X-CMD

Jede Funktion in X-CMD ist als <u>Modul</u> in Shell-/awk-Code verpackt:

- Module werden **bedarfsgesteuert** geladen, ausgenommen die Kernmodule
- Überwiegend in POSIX Shell implementiert, damit sie leichtgewichtig bleiben
- Leistungskritische Funktionen nutzen Shell-Wrapper um Open-Source-Binaries

Module rufst du direkt über `x <module-name>` auf. Gängige Module bieten zusätzlich direkte Funktionsaufrufe.

::::ul
:::li Kompression und Dekompression: zuz-Modul
- `x z` ruft `x zuz z` auf und komprimiert Dateien anhand ihrer Endung
- `x uz` entpackt Archive aller Formate
- [=> zuz-Dokumentation](/de/mod/zuz.md)
:::

:::li Verbessertes cd: cd-Modul
- Eine erweiterte Version von cd, vergleichbar mit autojump und z
- `cd` ruft `x cd` auf und ermöglicht flexibles Wechseln von Verzeichnissen
- Alias setzen: `alias c='x cd'`
- [=> cd-Dokumentation](/de/mod/cd.md)
:::

:::li Theme-Wechsel: theme-Modul
`x theme` wählt Themes aus und unterstützt bash/zsh/dash/ash
- [Dokumentation des theme-Moduls](/de/mod/theme.md)
- [Schnellstart für Themes](/de/theme/.md)
:::

:::li Umgebungsverwaltung: env-Modul
Kombiniert nvm + pyenv + sdkman + direnv. Ähnliche Funktionalität wie asdf, aber mit einer anderen zugrunde liegenden Implementierung
- [Dokumentation des env-Moduls](/de/mod/env.md)
:::

:::li Arbeitsbereichsverwaltung: ws-Modul
Bietet Umgebungsverwaltung für <sup>Arbeitsbereiche</sup> mit anpassbaren Umgebungsvariablen und eigenen Skriptmodulen
- [Dokumentation des ws-Moduls](/de/mod/ws.md)
:::
::::

## Kernmodule: env und pkg

X-CMD bietet Download, Nutzung und Verwaltung für Werkzeugketten mit mehreren Versionen:

- **env**: Realisiert die Umgebungsverwaltung
- **pkg**: Benutzerfreundliches Wrapper-Modul

X-CMD ist kein umfassender Paketmanager. Seine Kernziele:

1. Entwicklungslaufzeiten bereitstellen, damit Skripte schnell einsatzbereit sind (ohne sudo, ohne manuelle Installation)
2. Gängige Werkzeuge bereitstellen, die keine sudo-Rechte erfordern
3. Werkzeuge sind plattformübergreifend, damit plattformübergreifende Skripte leicht zu schreiben sind

- [env](/de/mod/env.md) Modul-Dokumentation
- [pkg-Liste](/de/pkg/.md)

## Nutzungsmuster für Software

::::ol
:::li Temporäre Nutzung
`x <software-name>` lädt bei Bedarf herunter und führt sofort aus, **Nicht-Installationsmodus**
- Software kann nur über `x <software-name>` aufgerufen werden
- Schnell und ohne die Umgebung des Nutzers zu verschmutzen
:::

:::li Installation in die aktuelle Umgebung
`x env try jq` installiert jq in der aktuellen Umgebung
- Kann direkt mit `jq` aufgerufen werden
- Verändert die Umgebungsvariablen der aktuellen Shell, ohne andere Shells zu beeinflussen
:::

:::li Globale Installation
`x env use jq` für die globale Installation
- Binärdateien landen im bin-Verzeichnis von x-cmd
- Werden automatisch zu `$PATH` hinzugefügt und stehen allen Shells zur Verfügung
:::
::::

::: warning Ausnahmen bei Umgebungsvariablen
Manche Software braucht nach der Installation zusätzliche Umgebungsvariablen, etwa ältere Java-Versionen mit `JAVA_HOME`.

- Umgebungsvariablen werden nur in der aktuellen Shell und in neu gestarteten Shells geladen
- Andere Shells müssen neu gestartet werden oder `x env boot java` verwenden
:::

## Weitere Module

Die [=> Modulliste](/de/mod/.md) enthält gängige, stabile Module. Nicht aufgeführte Module sind ebenfalls verfügbar, ihre Dokumentation steht aber noch aus und die Funktionen können sich ändern.

## FAQ

:::details Wann werden Module in Entwicklung veröffentlicht? {open}

Derzeit entstehen rund 200 Module. Wegen knapper Ressourcen werden nur die nötigsten Module veröffentlicht.
:::

:::details Wie kann ich die Arbeit von x-cmd unterstützen? {open}

- [x-cmd hub](https://hub.x-cmd.com) / [Schnellstart für den hub](/de/start/hub.md)
- [x-cmd-Sponsoring-Programm](/de/support.md)
:::

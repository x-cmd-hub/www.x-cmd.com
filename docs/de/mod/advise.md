---
url: /de/mod/advise.md
---
# x advise

Liefert über die advise jso Vorschläge für den aktuellen Befehl (Vollständigung, Hilfe ...)


::: tip
In einer interaktiven Shell (zsh &gt; 5.0 oder bash) kann mit Tab die VOLLSTÄNDIGKEITsinformation abgerufen werden
:::

::: tip Die Variable `___X_CMD_ADVISE_DISABLE` auf 1 gesetzt deaktiviert die Funktion zur Befehlsvervollständigung von advise.
Die Variable `___X_CMD_ADVISE_WITHOUT_DESC` auf 1 gesetzt steuert, ob bei der automatischen VOLLSTÄNDIGKEIT Beschreibungsinformationen angezeigt werden.

Die Variable `___X_CMD_LANG` steuert die bei der automatischen VOLLSTÄNDIGKEIT angezeigte Sprache (zh oder en)
:::

::: tip
Wenn die Variable `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` auf 1 gesetzt wird, löst das Einrichten von x-cmd in einer NON-POSIX-SHELL-Umgebung (elv, fish, nu, onsh, tcsh) die Aktivierung der advise-Injektion aus.
:::


## Beispiele

Beispiel: advise-Spezifikation ansehen (KI-Schnellstart)

```sh
x advise spec
```

Beispiel: geladene advise-jso-Dateien auflisten

```sh
x advise ls
```

Beispiel: advise-jso-Inhalt von tldr ansehen

```sh
x advise cat tldr
```

Beispiel: VOLLSTÄNDIGKEITskonfiguration für einen Befehl laden

```sh
x advise init tldr tldr/advise.jso
```

Beispiel: alle VOLLSTÄNDIGKEITspakete aktualisieren

```sh
x advise man update all
```

Beispiel: Carapace als externes VOLLSTÄNDIGKEITswerkzeug verwenden

```sh
x advise addon use carapace
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x advise ls](/de/mod/advise/ls.md) | Alle verfügbaren advise-jso-Dateien anzeigen |
| [x advise rm](/de/mod/advise/rm.md) | Die angegebenen, geladenen advise-jso-Dateien löschen; ohne Angabe werden standardmäßig alle gelöscht |
| [x advise which](/de/mod/advise/which.md) | Gibt den Pfad der geladenen advise-jso-Datei zurück |
| [x advise cat](/de/mod/advise/cat.md) | Zeigt die angegebene advise-jso-Datei an. |
| [x advise init](/de/mod/advise/init.md) | Mithilfe der advise-jso-Datei die Befehlsvervollständigung laden |
| [x advise addon](/de/mod/advise/addon.md) | Auswählen, ob externe Werkzeuge für die Befehlsvervollständigung verwendet werden sollen |
| [x advise spec](/de/mod/advise/spec.md) | Die advise-Spezifikationsdokumentation anzeigen |
| [x advise man](/de/mod/advise/man.md) | advise-jso-Dateien von x-cmd/advise und bash/zsh-completion verwalten |
| [x advise autoload](/de/mod/advise/autoload.md) | Den automatischen Lademodus für x-cmd-Befehlsvervollständigungen verwalten |

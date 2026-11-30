---
url: /de/mod/is.md
---
# x is

Wertprüfungswerkzeug zur Überprüfung, ob Werte erwartete Bedingungen erfüllen.

Unterstützt die Stapelprüfung mehrerer Werte und gibt nur dann Erfolg zurück, wenn alle bestehen.


::: tip Bewährte Praktiken:
1. Werte stapelweise prüfen: 'x is int 1 2 3 4 5'
2. Ungesetzte Variablen prüfen: 'x is unset VAR1 VAR2'
3. Prüfen, ob eine Datei die neueste ist: 'x is newest target src/* lib/*'
:::


## Beispiele

Ganzzahlen prüfen: mehrere Werte stapelweise als Ganzzahlen verifizieren

```sh
x is int 42 100 -5 0
```

Fließkommazahlen prüfen: mehrere Werte stapelweise als Fließkommazahlen verifizieren

```sh
x is float 3.14 -2.5 .5
```

Positive Werte prüfen: mehrere Werte stapelweise als ≥0 verifizieren

```sh
x is positive 1 10 100
```

Negative Werte prüfen: mehrere Werte stapelweise als &lt;0 verifizieren

```sh
x is negative -1 -10 -100
```

Bereichsprüfung: sicherstellen, dass Werte in [1,100] liegen

```sh
x is minmax 1 100 50 75
```

Gleichheit: prüfen, ob alle Werte gleich sind

```sh
x is eq "a" "a" "a"
```

Mitgliedschaft: prüfen, ob der Wert in der Kandidatenliste steht

```sh
x is within "ok" pending success failed
```

Getrennte Liste: Mitgliedschaft in kommagetrennter Liste prüfen

```sh
x is in "b" "a,b,c,d"
```

IP-Prüfung: sicherstellen, dass Werte IPv4-Adressen sind

```sh
x is ip 192.168.1.1 10.0.0.1
```

Dateialter: prüfen, ob die Datei neuer als die Treffer ist

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

Dateialter: prüfen, ob die Datei älter als die Treffer ist

```sh
x is oldest cache.txt /tmp/*.tmp
```

Variablenprüfung: sicherstellen, dass Variablen nicht gesetzt sind

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

Interaktiv: prüfen, ob eine interaktive Sitzung läuft

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: prüfen, ob in Windows Subsystem for Linux ausgeführt wird

```sh
x is wsl && echo "In WSL"
```

Termux: prüfen, ob im Android-Terminal Termux ausgeführt wird

```sh
x is termux && echo "In Termux"
```

Eignung: prüfen, ob die Umgebung advise-Funktionen unterstützt

```sh
x is suitable_advise_env && x advise enable
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x is int](/de/mod/is/int.md) | Prüfen, ob der Wert eine Ganzzahl ist. Stapelprüfung unterstützt, alle müssen bestehen |
| [x is float](/de/mod/is/float.md) | Prüfen, ob der Wert eine Fließkommazahl ist (muss Dezimalpunkt enthalten). Stapel unterstützt |
| [x is positive](/de/mod/is/positive.md) | Prüfen, ob der Wert eine positive Ganzzahl ist (≥0). Stapelprüfung unterstützt |
| [x is negative](/de/mod/is/negative.md) | Prüfen, ob der Wert eine negative Ganzzahl ist (&lt;0). Stapelprüfung unterstützt |
| [x is minmax](/de/mod/is/minmax.md) | Prüfen, ob der Wert im Bereich [min,max] liegt. Format: x is minmax MIN MAX VALUE... |
| [x is eq](/de/mod/is/eq.md) | Prüfen, ob mehrere Werte gleich sind. Liest von stdin, wenn keine Argumente |
| [x is within](/de/mod/is/within.md) | Prüfen, ob der erste Wert in der folgenden Kandidatenliste liegt |
| [x is in](/de/mod/is/in.md) | Mitgliedschaft in einer getrennten Liste prüfen, standardmäßig Komma. Trennzeichen per Suffix: in-, in_, in:, in/, in&#124; für -, _, :, /, &#124;. Bz.: x is in a a,b,c |
| [x is ip](/de/mod/is/ip.md) | Prüfen, ob der Wert eine IPv4-Adresse ist. Stapelprüfung unterstützt |
| [x is newest](/de/mod/is/newest.md) | Prüfen, ob die erste Datei neuer als die anderen ist. Platzhalter unterstützt |
| [x is oldest](/de/mod/is/oldest.md) | Prüfen, ob die erste Datei älter als die anderen ist. Platzhalter unterstützt |
| [x is unset](/de/mod/is/unset.md) | Prüfen, ob die Variable nicht gesetzt ist. Stapelprüfung mehrerer Variablen unterstützt |
| [x is interactive](/de/mod/is/interactive.md) | Prüfen, ob die aktuelle Sitzung interaktiv ist (prüft PS1 oder $- enthält i) |
| [x is interactive_tty](/de/mod/is/interactive_tty.md) | Prüfen, ob stdin ein interaktives TTY ist ([ -t 0 ]) |
| [x is interactiveshell](/de/mod/is/interactiveshell.md) | Prüfen, ob die aktuelle Shell interaktiv ist (prüft, ob $- i enthält) |
| [x is repl](/de/mod/is/repl.md) | Prüfen, ob derzeit der REPL-Modus aktiv ist (prüft $___X_CMD_REPL) |
| [x is stdout2tty](/de/mod/is/stdout2tty.md) | Prüfen, ob stdout mit einem TTY verbunden ist ([ -t 1 ]) |
| [x is wsl](/de/mod/is/wsl.md) | Prüfen, ob in WSL ausgeführt wird (prüft uname -r und /proc/version) |
| [x is cygwin](/de/mod/is/cygwin.md) | Prüfen, ob in Cygwin ausgeführt wird (prüft OSTYPE und uname -o) |
| [x is msys](/de/mod/is/msys.md) | Prüfen, ob in einer MSYS/MinGW-Umgebung ausgeführt wird |
| [x is gitbash](/de/mod/is/gitbash.md) | Prüfen, ob in Git Bash ausgeführt wird (basierend auf MSYS + Git-spezifischen Variablen) |
| [x is termux](/de/mod/is/termux.md) | Prüfen, ob in Termux ausgeführt wird (prüft PREFIX und /data/data/com.termux) |
| [x is ish](/de/mod/is/ish.md) | Prüfen, ob in iSH ausgeführt wird (Alpine Linux auf iOS) |
| [x is suitable_pkg](/de/mod/is/suitable_pkg.md) | Prüfen, ob die Umgebung für die Paketinstallation geeignet ist |
| [x is suitable_advise_env](/de/mod/is/suitable_advise_env.md) | Prüfen, ob die Umgebung advise unterstützt (benötigt interactive+TTY+TERM) |
| [x is suitable_advise_repl](/de/mod/is/suitable_advise_repl.md) | Prüfen, ob die Umgebung advise-REPL-Funktionen unterstützt |

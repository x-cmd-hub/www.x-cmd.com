---
url: /de/mod/assert.md
---
# x assert

Werkzeug für Testassertionen zur Überprüfung von Testergebnissen.



Gibt bei einem Fehlschlag einen Exit-Code ungleich null zurück.

Projekt: https://github.com/x-bash/assert


::: tip Best Practices für Tests:
1. 'x assert -- [ test ]' für erfolgreiche Befehle verwenden
2. 'x assert ! cmd' für erwartete Fehlschläge verwenden
3. Variablen quotieren: 'x assert === "$a" "$b"'
4. Mit ^ negieren: 'x assert is-file ^nonexist'
5. Variablenleck: 'x assert var save' → Funktion aufrufen → 'x assert var cmp'
:::


## Beispiele

Test: überprüfen, ob der Befehl mit Rückgabe 0 erfolgreich ist

```sh
x assert true [ 1 -eq 1 ]
```

Test: überprüfen, ob der Befehl mit einem Code ungleich null fehlschlägt

```sh
x assert ! false
```

Test: stderr ignorieren und prüfen, ob der Befehl erfolgreich ist

```sh
x assert exit-0 noisy_cmd
```

Test: mehrere Werte stapelweise auf Ganzzahl prüfen

```sh
x assert is-int 1 2 3 4 5
```

Test: mehrere Fließkommazahlen stapelweise prüfen

```sh
x assert is-float 3.14 2.718 0.5
```

Test: mehrere positive ganze Zahlen (&gt;0) stapelweise prüfen

```sh
x assert is-positive 42 100 999
```

Test: mehrere Variablen stapelweise als gesetzt prüfen

```sh
x assert is-set HOME PATH USER
```

Test: mehrere Variablen stapelweise als nicht gesetzt prüfen (^Negation)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

Test: prüfen, ob mehrere Werte alle gleich sind (3+)

```sh
x assert === "$a" "$b" "$c" "$d"
```

Test: prüfen, ob der Wert in mehreren Kandidaten enthalten ist

```sh
x assert == "$status" pending running completed failed
```

Test: komplexer regulärer Ausdruck

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

Test: glob passt auf eine von mehreren Mustern (4+)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

Test: mehrere Dateien stapelweise auf Existenz prüfen

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

Test: mehrere Verzeichnisse stapelweise auf Existenz prüfen

```sh
x assert is-folder /tmp /var /home
```

Test: mehrere Dateien stapelweise auf Nichtexistenz prüfen (^Negation)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

Test: stdout-Ausgabe prüfen (Heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

Test: stdout-Ausgabe prüfen (Pipe)

```sh
echo expected | x assert stdout cat
```

Test: stderr-Ausgabe prüfen

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

Test: benutzerdefinierten Exit-Code prüfen

```sh
x assert return-42 mycmd
```

Test: Variablen-Snapshot speichern

```sh
x assert var save
```

Test: Snapshots vergleichen (Variablenleck erkennen)

```sh
x assert var cmp
```

Test: prüfen, ob eine Funktion versehentlich globale Variablen verändert

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

Test: neue Variable my_func_result zulassen (+deklarieren)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

Test: Änderung der Variablen count und status erlauben (:deklarieren)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

Test: prüfen, ob der Befehl mit einem bestimmten Exit-Code fehlschlägt

```sh
x assert exit-42 false
```

Test: mehrere Assertions zur komplexen Validierung kombinieren

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Verwendung

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--`, `true` | Erwartet, dass der Befehl erfolgreich ist (Rückgabe 0). Beispiel: x assert -- [ -f file ] |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x assert set-errexit](/de/mod/assert/set-errexit.md) | Fehlerabbruchmodus aktivieren: Skript bei Assertionsfehler sofort beenden |
| [x assert unset-errexit](/de/mod/assert/unset-errexit.md) | Fehlerabbruchmodus deaktivieren |
| [x assert var](/de/mod/assert/var.md) | Variablen-Snapshot: save speichert, cmp vergleicht Änderungen (+neu/-entfernt/:geändert), print gibt aus |
| [x assert is-nonempty](/de/mod/assert/is-nonempty.md) | Erwartet, dass die Datei nicht leer ist (Größe &gt; 0) |
| [x assert is-int](/de/mod/assert/is-int.md) | Erwartet Ganzzahl(en). Unterstützt mehrere Werte |
| [x assert is-float](/de/mod/assert/is-float.md) | Erwartet Fließkommazahl(en) |
| [x assert is-positive](/de/mod/assert/is-positive.md) | Erwartet positive ganze Zahl (&gt;0). Hinweis: 0 ist nicht positiv |
| [x assert is-eq](/de/mod/assert/is-eq.md) | Erwartet, dass zwei Werte gleich sind |
| [x assert is-set](/de/mod/assert/is-set.md) | Erwartet, dass die Variable gesetzt ist. Mit ^var auf nicht gesetzt prüfen |
| [x assert is-exsited](/de/mod/assert/is-exsited.md) | Erwartet, dass Datei/Verzeichnis existiert |
| [x assert is-file](/de/mod/assert/is-file.md) | Erwartet reguläre Datei |
| [x assert is-folder](/de/mod/assert/is-folder.md) | Erwartet Verzeichnis |
| [x assert is-pipe](/de/mod/assert/is-pipe.md) | Erwartet benannte Pipe (FIFO) |
| [x assert is-socket](/de/mod/assert/is-socket.md) | Erwartet Socket-Datei |
| [x assert is-link](/de/mod/assert/is-link.md) | Erwartet symbolischen Link |
| [x assert is-readable](/de/mod/assert/is-readable.md) | Erwartet, dass die Datei lesbar ist |
| [x assert is-writable](/de/mod/assert/is-writable.md) | Erwartet, dass die Datei beschreibbar ist |
| [x assert is-executable](/de/mod/assert/is-executable.md) | Erwartet, dass die Datei ausführbar ist |
| [x assert ===](/de/mod/assert/===.md) | Erwartet, dass alle Werte gleich sind |
| [x assert ==](/de/mod/assert/==.md) | Erwartet, dass der erste Wert mit einem aus der Liste übereinstimmt |
| [x assert =-](/de/mod/assert/=-.md) | Erwartet, dass der Wert dem Case-Muster entspricht (glob) |
| [x assert ==-](/de/mod/assert/==-.md) | Erwartet, dass der Wert in den angegebenen Werten enthalten ist (Groß-/Kleinschreibung egal) |
| [x assert stdout](/de/mod/assert/stdout.md) | Erwartet, dass stdout dem von stdin gelieferten Inhalt entspricht (Heredoc-Stil) |
| [x assert stderr](/de/mod/assert/stderr.md) | Erwartet, dass stderr dem von stdin gelieferten Inhalt entspricht |
| [x assert ypart](/de/mod/assert/ypart.md) | Erwartet, dass der yml-Inhalt den erwarteten Inhalt enthält oder entspricht |

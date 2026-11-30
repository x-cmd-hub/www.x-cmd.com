---
url: /de/mod/tee.md
---
# x tee

Führt einen Befehl aus und schreibt dessen Ausgabe sowohl nach stdout als auch in eine Datei.

Anders als beim herkömmlichen Pipe-tee bleibt hier der Exit-Code des Befehls

und die Änderungen der Umgebungsvariablen durch die Named-Pipe-Technik erhalten.

## Beispiele

Beispiel: Bauen und protokollieren (Exit-Code bleibt für CI-Prüfungen erhalten)

```sh
x tee output.txt -- make build
```

Beispiel: Mit Protokollierung bereitstellen (Exit-Code bei Fehlschlag verfügbar)

```sh
x tee deploy.log -- ./deploy.sh
```

Beispiel: Tests ausführen und Ergebnisse speichern (Fehlerstatus bleibt erhalten)

```sh
x tee results.txt -- pytest tests/
```

Beispiel: Mehrere Befehle (eval verwenden, um Shell-Operatoren zu kapseln)

```sh
x tee -a build.log -- eval 'make clean && make'
```

Beispiel: Sowohl stdout als auch stderr in eine Datei umleiten

```sh
x tee /tmp/build.log -- make 2>&1
```

## Verwendung

```sh
x tee
```
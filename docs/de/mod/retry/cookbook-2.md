---
url: /de/mod/retry/cookbook-2.md
---

# x retry – Unterstützte Wiederholungsziele

Da ein binäres retry-Kommando nur externe Befehle wiederholen kann und keine in der aktuellen Shell definierten Shell-Funktionen, ist es das Entwurfsziel des Moduls `x retry`, auch Shell-Funktionen zu unterstützen.

Bei tieferer Nutzung gibt es aber immer noch einige Fälle, die eine besondere Behandlung erfordern. Diese decken wir hier ab:

## Über Alias definierte Befehle wiederholen

Da sich ein Alias wie ein Makro verhält und beim Definieren expandiert werden muss, hängt seine Ausführung von der Funktion `eval` ab.

Definieren wir zum Beispiel ein Alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

Wenn du direkt `x retry watch-some-file` verwendest, erhältst du `command not found`.

In diesem Fall kannst du `x retry eval 'watch-some-file'` verwenden

Grundsätzlich gilt: **Das Verhalten von Aliases kann in manchen POSIX-Shells etwas komplex sein, wir empfehlen daher, möglichst immer Funktionen zu verwenden**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## Umgebungsvariablen übergeben

Zum Beispiel, wenn der auszuführende Befehl Umgebungsvariablen benötigt

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**Methode 1**: Umgebungsvariablen vor `retry` setzen

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**Methode 2**: `eval` verwenden

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

Tatsächlich ziehen wir in Betracht, Methode 3 umzusetzen:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

Methode 3 ist derzeit nicht umgesetzt, weil wir keinen nötigen Anwendungsfall gefunden haben. Wenn dir ein Szenario begegnet, das weder zu Methode 1 noch zu Methode 2 passt, [lass es uns wissen](https://x-cmd.com/start/community).

## Im selben Shell definierte Funktionen in nushell (oder fish, pwsh, elvish usw.) wiederholen

Das wird derzeit nicht unterstützt, weil x-cmd in Nicht-POSIX-Shell-Umgebungen als externer Befehl läuft und in nushell definierte Funktionen nicht übergeben werden können.

Ähnlich wie bei `x cd` planen wir aber, künftig eine eigene Implementierung bereitzustellen, um diese Funktion zu ermöglichen.

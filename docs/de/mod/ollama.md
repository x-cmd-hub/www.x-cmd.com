---
url: /de/mod/ollama.md
---
# x ollama

Das Befehlszeilen-Clientprogramm für Ollama, einem Open-Source-Framework zum Ausführen großer Sprachmodelle lokal.

## Beispiele

Interaktive Benutzeroberfläche zum Ansehen und Herunterladen von Remote-Modellen

```sh
x ollama la
```

Lokal heruntergeladene Modelle anzeigen

```sh
x ollama ls
```

Den Dateiinhalt ins Chinesische übersetzen (mit Alias)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Chatten auf Basis von Wikipedia-Inhalten zu CentOS

```sh
x wkp extract CentOS | @o
```

Den Inhalt der Datei ins Chinesische übersetzen

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

ollama installieren

```sh
x ollama install
```

mistral-Modell herunterladen

```sh
x ollama pull mistral
```
## Einführung



Das Modul x ollama ist ein Kommandozeilen-Client für Ollama, einem Open-Source-Framework, mit dem große Sprachmodelle lokal betrieben werden. Es wird von x-cmd angetrieben und ist hauptsächlich mit Posix Shell, AWK und Curl umgesetzt.

## Verwendung

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--help`, `-h` | Hilfe zu ollama |
| `--version`, `-v` | Versionsinformationen anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ollama init](/de/mod/ollama/init.md) | Die Konfiguration im interaktiven Modus initialisieren |
| [x ollama --cfg](/de/mod/ollama/--cfg.md) | Konfiguration des Modells verwalten |
| [x ollama chat](/de/mod/ollama/chat.md) | Mit dem Modell chatten |
| [x ollama install](/de/mod/ollama/install.md) | ollama installieren |
| [x ollama uninstall](/de/mod/ollama/uninstall.md) | ollama deinstallieren |
| [x ollama serve](/de/mod/ollama/serve.md) | ollama starten |
| [x ollama create](/de/mod/ollama/create.md) | Ein Modell aus einer Modelfile erstellen |
| [x ollama la](/de/mod/ollama/la.md) | Interaktive Benutzeroberfläche zum Ansehen und Verwalten von Remote-Modellen |
| [x ollama show](/de/mod/ollama/show.md) | Informationen zu einem Modell anzeigen |
| [x ollama run](/de/mod/ollama/run.md) | Ein Modell ausführen |
| [x ollama pull](/de/mod/ollama/pull.md) | Ein Modell aus einer Registry ziehen |
| [x ollama push](/de/mod/ollama/push.md) | Ein Modell in eine Registry hochladen |
| [x ollama help](/de/mod/ollama/help.md) | Hilfe zu einem beliebigen Befehl |
| [x ollama ls](/de/mod/ollama/ls.md) | Lokal heruntergeladene Modelle anzeigen |
| [x ollama cp](/de/mod/ollama/cp.md) | Ein Modell kopieren |
| [x ollama rm](/de/mod/ollama/rm.md) | Ein Modell entfernen |

---
url: /de/mod/writer.md
---
# x writer

Verwenden von KI-Modellen zur Textverarbeitung

## Beispiele

Mit KI ins Chinesische übersetzen

```sh
echo hello world | @zh
```

Mit KI ins Chinesische übersetzen

```sh
@zh hello world
```

Mit KI ins Spanische übersetzen

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

Eine Zusammenfassung des Textes auf Chinesisch erstellen

```sh
cat ./txt | @zh abs
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x writer init](/de/mod/writer/init.md) | Die Proxy-Konfiguration im interaktiven Modus initialisieren |
| [x writer --cfg](/de/mod/writer/--cfg.md) | Konfigurationsverwaltung für KI-Modell und Standardverhalten |
| [x writer abs](/de/mod/writer/abs.md) | Zusammenfassungen für Texte schreiben |
| [x writer refine](/de/mod/writer/refine.md) | Text verfeinern |
| [x writer expand](/de/mod/writer/expand.md) | Text erweitern |
| [x writer tran](/de/mod/writer/tran.md) | Text übersetzen |
| [x writer explain](/de/mod/writer/explain.md) | Text erklären |
| [x writer polish](/de/mod/writer/polish.md) | Text stilvoll und freundlich formulieren |

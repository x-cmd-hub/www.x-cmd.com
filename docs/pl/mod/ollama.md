---
url: /pl/mod/ollama.md
---
# x ollama

Narzędzie wiersza poleceń Ollama, otwartoźródłowy framework do lokalnego uruchamiania dużych modeli językowych.

## Przykłady

Interaktywny UI do przeglądania i pobierania modeli zdalnych

```sh
x ollama la
```

Wyświetl modele pobrane lokalnie

```sh
x ollama ls
```

Przetłumacz zawartość pliku na chiński (używając aliasu)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Czatowanie na podstawie treści Wikipedii o CentOS

```sh
x wkp extract CentOS | @o
```

Przetłumacz zawartość pliku na chiński

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Zainstaluj ollama

```sh
x ollama install
```

Pobierz model mistral

```sh
x ollama pull mistral
```
## Wprowadzenie

Moduł x ollama to klient wiersza poleceń dla Ollama — otwartego frameworka do uruchamiania dużych modeli językowych lokalnie, sterowany przez x-cmd i zaimplementowany przede wszystkim w Posix Shell, AWK i Curl.

## Użycie

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--help`, `-h` | Pomoc dla ollama |
| `--version`, `-v` | Pokaż informacje o wersji |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ollama init](/pl/mod/ollama/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x ollama --cfg](/pl/mod/ollama/--cfg.md) | Zarządzanie konfiguracją modelu |
| [x ollama chat](/pl/mod/ollama/chat.md) | Czat z modelem |
| [x ollama install](/pl/mod/ollama/install.md) | Zainstaluj ollama |
| [x ollama uninstall](/pl/mod/ollama/uninstall.md) | Odinstaluj ollama |
| [x ollama serve](/pl/mod/ollama/serve.md) | Uruchom ollama |
| [x ollama create](/pl/mod/ollama/create.md) | Utwórz model na podstawie pliku Modelfile |
| [x ollama la](/pl/mod/ollama/la.md) | Interaktywny UI do przeglądania i zarządzania modelami zdalnymi |
| [x ollama show](/pl/mod/ollama/show.md) | Wyświetl informacje o modelu |
| [x ollama run](/pl/mod/ollama/run.md) | Uruchom model |
| [x ollama pull](/pl/mod/ollama/pull.md) | Pobierz model z rejestru |
| [x ollama push](/pl/mod/ollama/push.md) | Wyślij model do rejestru |
| [x ollama help](/pl/mod/ollama/help.md) | Pomoc dla dowolnego polecenia |
| [x ollama ls](/pl/mod/ollama/ls.md) | Wyświetl modele pobrane lokalnie |
| [x ollama cp](/pl/mod/ollama/cp.md) | Kopiuj model |
| [x ollama rm](/pl/mod/ollama/rm.md) | Usuń model |

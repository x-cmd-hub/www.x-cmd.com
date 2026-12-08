---
url: /pl/mod/qywx/abot.md
---
# x qywx abot

Wysyłanie wiadomości i zarządzanie usługą nasłuchu za pomocą inteligentnego bota WXwork

## Przykłady

Wysyłanie wiadomości tekstowych za pomocą inteligentnego bota

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Uruchom usługę nasłuchu inteligentnego bota

```sh
x qywx abot service start
```

Pokaż ścieżkę pliku danych wskazanego czatu

```sh
x qywx abot data which <chat_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | Wysyłanie wiadomości za pomocą inteligentnego bota WXwork |
| [x qywx abot service](#x-qywx-abot-service) | Zarządzanie usługą nasłuchu inteligentnego bota |
| [x qywx abot data](#x-qywx-abot-data) | Zarządzanie plikami danych inteligentnego bota |


### x qywx abot send

Wysyłanie wiadomości za pomocą inteligentnego bota WXwork


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

Wyślij plik do wskazanego czatu

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | Wysyłanie wiadomości tekstowych |
| [x qywx abot send --image](#x-qywx-abot-send-image) | Wysyłanie wiadomości z obrazami |
| [x qywx abot send --file](#x-qywx-abot-send-file) | Wysyłanie plików |


### x qywx abot send --text

Wysyłanie wiadomości tekstowych


- **Użycie**:

```sh
x qywx abot send --text [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Identyfikator czatu |
| `--chat_type` 0&#124;1&#124;2 | Typ czatu. 1: prywatny; 2: grupowy; 0 lub pusty: zgodny |


### x qywx abot send --image

Wysyłanie wiadomości z obrazami


- **Użycie**:

```sh
x qywx abot send --image [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Identyfikator czatu |
| `--chat_type` 0&#124;1&#124;2 | Typ czatu. 1: prywatny; 2: grupowy; 0 lub pusty: zgodny |


### x qywx abot send --file

Wysyłanie plików


- **Użycie**:

```sh
x qywx abot send --file [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Identyfikator czatu |
| `--chat_type` 0&#124;1&#124;2 | Typ czatu. 1: prywatny; 2: grupowy; 0 lub pusty: zgodny |


### x qywx abot service

Zarządzanie usługą nasłuchu inteligentnego bota


- **Przykłady**:

Uruchom usługę nasłuchu

```sh
x qywx abot service start
```

Zatrzymaj usługę nasłuchu

```sh
x qywx abot service stop
```

Sprawdź stan usługi

```sh
x qywx abot service status
```

Przeglądaj logi usługi

```sh
x qywx abot service log <chat_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | Uruchom usługę nasłuchu inteligentnego bota |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | Zatrzymaj usługę nasłuchu inteligentnego bota |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | Uruchom ponownie usługę nasłuchu inteligentnego bota |
| [x qywx abot service status](#x-qywx-abot-service-status) | Pokaż stan usługi nasłuchu inteligentnego bota |
| [x qywx abot service log](#x-qywx-abot-service-log) | Pokaż logi usługi nasłuchu inteligentnego bota |


### x qywx abot service start

Uruchom usługę nasłuchu inteligentnego bota


- **Użycie**:

```sh
x qywx abot service start
```

### x qywx abot service stop

Zatrzymaj usługę nasłuchu inteligentnego bota


- **Użycie**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

Uruchom ponownie usługę nasłuchu inteligentnego bota


- **Użycie**:

```sh
x qywx abot service restart
```

### x qywx abot service status

Pokaż stan usługi nasłuchu inteligentnego bota


- **Użycie**:

```sh
x qywx abot service status
```

### x qywx abot service log

Pokaż logi usługi nasłuchu inteligentnego bota


- **Użycie**:

```sh
x qywx abot service log
```

### x qywx abot data

Zarządzanie plikami danych inteligentnego bota


- **Przykłady**:

Pokaż ścieżkę pliku danych wskazanego czatu

```sh
x qywx abot data which <chat_id>
```

- **Użycie**:

```sh
x qywx abot data
```
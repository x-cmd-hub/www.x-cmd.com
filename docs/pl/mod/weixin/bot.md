---
url: /pl/mod/weixin/bot.md
---
# x weixin bot

Funkcje bota WeChat

## Przykłady

Wyślij wiadomość tekstową do bota WeChat

```sh
x weixin bot send --text "Hello from WeChat bot"
```

Wyślij obraz do bota WeChat

```sh
x weixin bot send --image /path/to/image.jpg
```

Wyślij plik do bota WeChat

```sh
x weixin bot send --file /path/to/file.pdf
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | Wyślij wiadomości do bota WeChat |
| [x weixin bot service](#x-weixin-bot-service) | Zarządzanie usługą Gateway |
| [x weixin bot data](#x-weixin-bot-data) | Pobierz rekordy czatu bota WeChat |


### x weixin bot send

Wyślij wiadomości do bota WeChat


- **Przykłady**:

Wyślij wiadomość tekstową do bota WeChat

```sh
x weixin send --text "Hello from WeChat bot"
```

Wyślij obraz do bota WeChat

```sh
x weixin send --image /path/to/image.jpg
```

Wyślij plik do bota WeChat

```sh
x weixin send --file /path/to/file.pdf
```

- **Użycie**:

```sh
x weixin bot send
```

### x weixin bot service

Zarządzanie usługą Gateway


- **Przykłady**:

Przykład: rozpocznij nasłuch wiadomości

```sh
x weixin service start
```

Przykład: zatrzymaj usługę Gateway

```sh
x weixin service stop
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | Uruchom usługę Gateway |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | Zatrzymaj usługę Gateway |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | Uruchom ponownie usługę Gateway |
| [x weixin bot service status](#x-weixin-bot-service-status) | Pokaż stan usługi Gateway i sprawdź Gateway |
| [x weixin bot service log](#x-weixin-bot-service-log) | Pokaż dziennik usługi Gateway |


### x weixin bot service start

Uruchom usługę Gateway


- **Użycie**:

```sh
x weixin bot service start
```

### x weixin bot service stop

Zatrzymaj usługę Gateway


- **Użycie**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

Uruchom ponownie usługę Gateway


- **Użycie**:

```sh
x weixin bot service restart
```

### x weixin bot service status

Pokaż stan usługi Gateway i sprawdź Gateway


- **Użycie**:

```sh
x weixin bot service status
```

### x weixin bot service log

Pokaż dziennik usługi Gateway


- **Użycie**:

```sh
x weixin bot service log
```

### x weixin bot data

Pobierz rekordy czatu bota WeChat


- **Przykłady**:

Pokaż ścieżkę pliku danych

```sh
x weixin bot data which
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | Pokaż ścieżkę pliku danych |


### x weixin bot data which

Pokaż ścieżkę pliku danych


- **Użycie**:

```sh
x weixin bot data which
```
---
url: /pl/mod/telegram/cookbook-1.md
---

# x telegram - wysyłanie wiadomości przez bota grupowego Telegrama

## Konfiguracja początkowa: ustawienie Bot Token i Chat ID

Aby zacząć wysyłać wiadomości przez bota w Telegramie, musisz najpierw uzyskać swój Bot Token i Chat ID. Wykonaj poniższe kroki:

::::ol
:::li Utwórz bota w Telegramie
Wyszukaj `BotFather` w Telegramie i postępuj zgodnie z jego instrukcjami, aby utworzyć nowego bota. Otrzymasz unikatowy Bot Token
:::

:::li Pobierz Chat ID
Możesz użyć jakiegoś narzędzia online lub Telegram Bot API, aby pobrać Chat ID swojej grupy lub kanału docelowego. Chat ID to liczba identyfikująca twoją grupę lub kanał
:::
::::

Po uzyskaniu Bot Token i Chat ID możesz użyć polecenia `init` lub `--cfg`, aby ukończyć konfigurację początkową. Polecenie `init` poprowadzi cię krok po kroku przez wprowadzanie danych.

```sh
x telegram init
```

**image demo**

::: tip
Możesz też bezpośrednio użyć polecenia --cfg, aby dodać Bot Token i Chat ID
:::

Bot Token i Chat ID możesz dodać bezpośrednio poleceniem `--cfg`:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## Wysyłanie prostych wiadomości tekstowych

Po ukończeniu konfiguracji początkowej możesz wysyłać proste wiadomości tekstowe:

```sh
x telegram send --text "x-cmd: nowa wersja opublikowana pomyślnie"
```

**image demo**

## Wysyłanie wiadomości z obrazkami

Aby wysłać wiadomość z obrazkiem, musisz podać ścieżkę do pliku:

```sh
x telegram send --image --file_path ./image.jpg
```

**image demo**

## Wysyłanie innych typów wiadomości

`x telegram` obsługuje wysyłanie różnych typów wiadomości, w tym: wideo, dźwięk, dokumenty i inne. Pełną listę poleceń i opis parametrów znajdziesz w `x telegram --help`. Na przykład, aby wysłać wideo:

```sh
x telegram send --video --file_path ./video.mp4
```

## Wysyłanie wiadomości za pomocą innych botów lub grup

`x telegram` może zarządzać konfiguracją wielu botów i grup.

### Użycie parametrów `--token` i `--chat_id`

Możesz tymczasowo wskazać inne Bot Tokeny i Chat ID, aby wysyłać wiadomości:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "A test message"
```

**image demo**

### Użycie profilu konfiguracji

Podobnie jak w `qywx`, możesz tworzyć profile konfiguracji, aby zarządzać wieloma botami i grupami.

Najpierw utwórz profil o nazwie `mybot` i zapisz w nim Bot Token oraz Chat ID:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

Następnie możesz wysyłać wiadomości, używając profilu `mybot`:

```sh
x telegram :mybot send --text "Wiadomość testowa z mybot"
```

**image demo**

::: warning
Pamiętaj, aby podstawić `<your_bot_token>` i `<your_chat_id>` swoim rzeczywistym Bot Tokenem i Chat ID
:::

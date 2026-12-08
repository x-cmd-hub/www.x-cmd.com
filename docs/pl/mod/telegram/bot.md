---
url: /pl/mod/telegram/bot.md
---
# x telegram bot

Wysyłanie wiadomości za pomocą bota grupowego Telegram

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x telegram bot send](#x-telegram-bot-send) | Wysyłanie wiadomości za pomocą bota grupowego Telegram |
| [x telegram bot service](#x-telegram-bot-service) | Zarządzanie usługą bramy |
| [x telegram bot data](#x-telegram-bot-data) | Zarządzaj plikami danych bota Telegram |


### x telegram bot send

Wysyłanie wiadomości za pomocą bota grupowego Telegram


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do kanału Telegram

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Wyślij wiadomość tekstową i zapisz ją w pliku danych

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

Wyślij obrazy a.png do grupy Telegram

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x telegram bot send --text](#x-telegram-bot-send-text) | Wyślij wiadomość tekstową |
| [x telegram bot send --raw](#x-telegram-bot-send-raw) | Wyślij surowy JSON |
| [x telegram bot send --contact](#x-telegram-bot-send-contact) | Wyślij kontakt telefoniczny |
| [x telegram bot send --dice](#x-telegram-bot-send-dice) | Wyślij animowane emoji wyświetlające losowe wartości |
| [x telegram bot send --location](#x-telegram-bot-send-location) | Wyślij lokalizację |
| [x telegram bot send --venue](#x-telegram-bot-send-venue) | Wyślij lokalizację na mapie z opisem miejsca |
| [x telegram bot send --poll](#x-telegram-bot-send-poll) | Wyślij wiadomość z ankietą |
| [x telegram bot send --stop_poll](#x-telegram-bot-send-stop-poll) | Zatrzymaj ankietę |
| [x telegram bot send --image](#x-telegram-bot-send-image) | Wyślij wiadomość z obrazem |
| [x telegram bot send --file](#x-telegram-bot-send-file) | Wyślij wiadomość z plikiem |
| [x telegram bot send --video_note](#x-telegram-bot-send-video-note) | Wyślij wiadomość z notatką wideo |
| [x telegram bot send --video](#x-telegram-bot-send-video) | Wyślij wiadomość wideo |
| [x telegram bot send --audio](#x-telegram-bot-send-audio) | Wyślij wiadomość audio |
| [x telegram bot send --voice](#x-telegram-bot-send-voice) | Wyślij wiadomość głosową |
| [x telegram bot send --animation](#x-telegram-bot-send-animation) | Wyślij wiadomość animowaną (GIF lub wideo H.264/MPEG-4 AVC bez dźwięku) |


### x telegram bot send --text

Wyślij wiadomość tekstową


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram bot send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do kanału Telegram

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Wyślij wiadomość tekstową i zapisz ją w pliku danych

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Użycie**:

```sh
x telegram bot send --text [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości w formacie tekstu Markdown |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--pipe`, `-p` | Określ, aby pobrać zawartość z potoku |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --raw

Wyślij surowy JSON


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram bot send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Użycie**:

```sh
x telegram bot send --raw [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Oryginalna treść wysłanej wiadomości w formacie JSON. Dane JSON można odczytać ze standardowego wejścia za pomocą „-“ |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--msg_type` | Podaj typ wiadomości |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |


### x telegram bot send --contact

Wyślij kontakt telefoniczny


- **Przykłady**:

Wyślij kontakt telefoniczny do grupy Telegram

```sh
x telegram bot send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Użycie**:

```sh
x telegram bot send --contact [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--phone_number` | Numer telefonu kontaktu |
| `--first_name` | Imię kontaktu |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --dice

Wyślij animowane emoji wyświetlające losowe wartości


- **Przykłady**:

Wyślij animowane emoji wyświetlające losowe wartości

```sh
x telegram bot send --dice --chatid "-967810017"
```

- **Użycie**:

```sh
x telegram bot send --dice [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --location

Wyślij lokalizację


- **Przykłady**:

Wyślij do grupy Telegram lokalizację na mapie o szerokości 52 i długości 53

```sh
x telegram bot send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Użycie**:

```sh
x telegram bot send --location [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--latitude` | Szerokość geograficzna lokalizacji |
| `--longitude` | Długość geograficzna lokalizacji |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --venue

Wyślij lokalizację na mapie z opisem miejsca


- **Przykłady**:

Wyślij do grupy Telegram lokalizację z opisem miejsca

```sh
x telegram bot send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Użycie**:

```sh
x telegram bot send --venue [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--title` | Nazwa lokalizacji |
| `--address` | Adres lokalizacji |
| `--latitude` | Szerokość geograficzna lokalizacji |
| `--longitude` | Długość geograficzna lokalizacji |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --poll

Wyślij wiadomość z ankietą


- **Przykłady**:

Wyślij ankietę do grupy Telegram

```sh
x telegram bot send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Użycie**:

```sh
x telegram bot send --poll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--question` | Pytanie ankiety, 1-300 znaków |
| `--options` | Lista 2-10 opcji odpowiedzi |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --stop_poll

Zatrzymaj ankietę


- **Użycie**:

```sh
x telegram bot send --stop_poll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--message_id` | Identyfikator oryginalnej wiadomości z ankietą |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram bot send --image

Wyślij wiadomość z obrazem


- **Przykłady**:

Wyślij obrazy a.png do grupy Telegram

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

Wyślij obraz i zapisz go w pliku danych

```sh
x telegram bot send --image --chatid "-967810017" --fp --file_path ./a.png
```

- **Użycie**:

```sh
x telegram bot send --image [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot send --file

Wyślij wiadomość z plikiem


- **Przykłady**:

Wyślij plik a.txt do grupy Telegram

```sh
x telegram bot send --file --chatid "-967810017" --file_path ./a.txt
```

Wyślij plik i zapisz go w pliku danych

```sh
x telegram bot send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Użycie**:

```sh
x telegram bot send --file [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot send --video_note

Wyślij wiadomość z notatką wideo


- **Przykłady**:

Wyślij notatkę wideo a.mp4 do grupy Telegram

```sh
x telegram bot send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Wyślij notatkę wideo i zapisz ją w pliku danych

```sh
x telegram bot send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram bot send --video_note [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot send --video

Wyślij wiadomość wideo


- **Przykłady**:

Wyślij wideo a.mp4 do grupy Telegram

```sh
x telegram bot send --video --chatid "-967810017" --file_path ./a.mp4
```

Wyślij wideo i zapisz je w pliku danych

```sh
x telegram bot send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram bot send --video [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot send --audio

Wyślij wiadomość audio


- **Przykłady**:

Wyślij dźwięk a.mp4 do grupy Telegram

```sh
x telegram bot send --audio --chatid "-967810017" --file_path ./a.mp4
```

Wyślij dźwięk i zapisz go w pliku danych

```sh
x telegram bot send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram bot send --audio [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot send --voice

Wyślij wiadomość głosową


- **Przykłady**:

Wyślij wiadomość głosową a.mp4 do grupy Telegram

```sh
x telegram bot send voice --chatid "-967810017" --file_path ./a.mp4
```

Wyślij wiadomość głosową i zapisz ją w pliku danych

```sh
x telegram bot send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram bot send --voice [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot send --animation

Wyślij wiadomość animowaną (GIF lub wideo H.264/MPEG-4 AVC bez dźwięku)


- **Przykłady**:

Wyślij plik animacji a.gif do grupy Telegram

```sh
x telegram bot send --animation --chatid "-967810017" --file_path ./a.gif
```

Wyślij animację i zapisz ją w pliku danych

```sh
x telegram bot send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Użycie**:

```sh
x telegram bot send --animation [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram bot service

Zarządzanie usługą bramy


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x telegram bot service start](#x-telegram-bot-service-start) | Uruchom usługę bramy |
| [x telegram bot service stop](#x-telegram-bot-service-stop) | Zatrzymaj usługę bramy |
| [x telegram bot service status](#x-telegram-bot-service-status) | Pokaż stan usługi bramy + wykonaj sondę bramy |
| [x telegram bot service log](#x-telegram-bot-service-log) | Pokaż dziennik usługi bramy |


### x telegram bot service start

Uruchom usługę bramy


- **Użycie**:

```sh
x telegram bot service start
```

### x telegram bot service stop

Zatrzymaj usługę bramy


- **Użycie**:

```sh
x telegram bot service stop
```

### x telegram bot service status

Pokaż stan usługi bramy + wykonaj sondę bramy


- **Użycie**:

```sh
x telegram bot service status
```

### x telegram bot service log

Pokaż dziennik usługi bramy


- **Użycie**:

```sh
x telegram bot service log
```

### x telegram bot data

Zarządzaj plikami danych bota Telegram


- **Przykłady**:

Pokaż ścieżkę pliku danych dla wskazanego czatu

```sh
x telegram bot data which <chat_id>
```

Wyświetl rekordy wysłanych wiadomości

```sh
x telegram bot data get <chat_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x telegram bot data get](#x-telegram-bot-data-get) | Wyświetl rekordy wysłanych wiadomości |


### x telegram bot data get

Wyświetl rekordy wysłanych wiadomości


- **Przykłady**:

Wyświetl rekordy wysłanych wiadomości dla wskazanego czatu

```sh
x telegram bot data get <chat_id>
```

- **Użycie**:

```sh
x telegram bot data get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator czatu |

---
url: /pl/mod/telegram/send.md
---
# x telegram send

Wysyłanie wiadomości za pomocą bota grupowego Telegram (odpowiednik `x telegram bot send`)

## Przykłady

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do kanału Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Wyślij wiadomość tekstową i zapisz ją w pliku danych

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

Wyślij obrazy a.png do grupy Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x telegram send --text](#x-telegram-send-text) | Wyślij wiadomość tekstową |
| [x telegram send --raw](#x-telegram-send-raw) | Wyślij surowy JSON |
| [x telegram send --contact](#x-telegram-send-contact) | Wyślij kontakt telefoniczny |
| [x telegram send --dice](#x-telegram-send-dice) | Wyślij animowane emoji wyświetlające losowe wartości |
| [x telegram send --location](#x-telegram-send-location) | Wyślij lokalizację |
| [x telegram send --venue](#x-telegram-send-venue) | Wyślij lokalizację na mapie z opisem miejsca |
| [x telegram send --poll](#x-telegram-send-poll) | Wyślij wiadomość z ankietą |
| [x telegram send --stop_poll](#x-telegram-send-stop-poll) | Zatrzymaj ankietę |
| [x telegram send --image](#x-telegram-send-image) | Wyślij wiadomość z obrazem |
| [x telegram send --file](#x-telegram-send-file) | Wyślij wiadomość z plikiem |
| [x telegram send --video_note](#x-telegram-send-video-note) | Wyślij wiadomość z notatką wideo |
| [x telegram send --video](#x-telegram-send-video) | Wyślij wiadomość wideo |
| [x telegram send --audio](#x-telegram-send-audio) | Wyślij wiadomość audio |
| [x telegram send --voice](#x-telegram-send-voice) | Wyślij wiadomość głosową |
| [x telegram send --animation](#x-telegram-send-animation) | Wyślij wiadomość animowaną (GIF lub wideo H.264/MPEG-4 AVC bez dźwięku) |


### x telegram send --text

Wyślij wiadomość tekstową


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do kanału Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Wyślij wiadomość tekstową i zapisz ją w pliku danych

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Użycie**:

```sh
x telegram send --text [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości w formacie tekstu Markdown |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--pipe`, `-p` | Określ, aby pobrać zawartość z potoku |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram send --raw

Wyślij surowy JSON


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Użycie**:

```sh
x telegram send --raw [FLAGS] <#1>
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


### x telegram send --contact

Wyślij kontakt telefoniczny


- **Przykłady**:

Wyślij kontakt telefoniczny do grupy Telegram

```sh
x telegram send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Użycie**:

```sh
x telegram send --contact [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--phone_number` | Numer telefonu kontaktu |
| `--first_name` | Imię kontaktu |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram send --dice

Wyślij animowane emoji wyświetlające losowe wartości


- **Przykłady**:

Wyślij animowane emoji wyświetlające losowe wartości

```sh
x telegram send --dice --chatid "-967810017"
```

- **Użycie**:

```sh
x telegram send --dice [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |


### x telegram send --location

Wyślij lokalizację


- **Przykłady**:

Wyślij do grupy Telegram lokalizację na mapie o szerokości 52 i długości 53

```sh
x telegram send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Użycie**:

```sh
x telegram send --location [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--latitude` | Szerokość geograficzna lokalizacji |
| `--longitude` | Długość geograficzna lokalizacji |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram send --venue

Wyślij lokalizację na mapie z opisem miejsca


- **Przykłady**:

Wyślij do grupy Telegram lokalizację z opisem miejsca

```sh
x telegram send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Użycie**:

```sh
x telegram send --venue [FLAGS]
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


### x telegram send --poll

Wyślij wiadomość z ankietą


- **Przykłady**:

Wyślij ankietę do grupy Telegram

```sh
x telegram send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Użycie**:

```sh
x telegram send --poll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--question` | Pytanie ankiety, 1-300 znaków |
| `--options` | Lista 2-10 opcji odpowiedzi |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz treść wysłanej wiadomości do pliku danych |


### x telegram send --stop_poll

Zatrzymaj ankietę


- **Użycie**:

```sh
x telegram send --stop_poll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--message_id` | Identyfikator oryginalnej wiadomości z ankietą |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |


### x telegram send --image

Wyślij wiadomość z obrazem


- **Przykłady**:

Wyślij obrazy a.png do grupy Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

- **Użycie**:

```sh
x telegram send --image [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram send --file

Wyślij wiadomość z plikiem


- **Przykłady**:

Wyślij plik a.txt do grupy Telegram

```sh
x telegram send --file --chatid "-967810017" --file_path ./a.txt
```

Wyślij plik i zapisz go w pliku danych

```sh
x telegram send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Użycie**:

```sh
x telegram send --file [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram send --video_note

Wyślij wiadomość z notatką wideo


- **Przykłady**:

Wyślij notatkę wideo a.mp4 do grupy Telegram

```sh
x telegram send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Wyślij notatkę wideo i zapisz ją w pliku danych

```sh
x telegram send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram send --video_note [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram send --video

Wyślij wiadomość wideo


- **Przykłady**:

Wyślij wideo a.mp4 do grupy Telegram

```sh
x telegram send --video --chatid "-967810017" --file_path ./a.mp4
```

Wyślij wideo i zapisz je w pliku danych

```sh
x telegram send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram send --video [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram send --audio

Wyślij wiadomość audio


- **Przykłady**:

Wyślij dźwięk a.mp4 do grupy Telegram

```sh
x telegram send --audio --chatid "-967810017" --file_path ./a.mp4
```

Wyślij dźwięk i zapisz go w pliku danych

```sh
x telegram send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram send --audio [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram send --voice

Wyślij wiadomość głosową


- **Przykłady**:

Wyślij wiadomość głosową a.mp4 do grupy Telegram

```sh
x telegram send voice --chatid "-967810017" --file_path ./a.mp4
```

Wyślij wiadomość głosową i zapisz ją w pliku danych

```sh
x telegram send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Użycie**:

```sh
x telegram send --voice [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x telegram send --animation

Wyślij wiadomość animowaną (GIF lub wideo H.264/MPEG-4 AVC bez dźwięku)


- **Przykłady**:

Wyślij plik animacji a.gif do grupy Telegram

```sh
x telegram send --animation --chatid "-967810017" --file_path ./a.gif
```

Wyślij animację i zapisz ją w pliku danych

```sh
x telegram send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Użycie**:

```sh
x telegram send --animation [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file_path` | Ścieżka do pliku |
| `--chatid` | Unikalny identyfikator docelowego czatu lub nazwa użytkownika docelowego kanału (w formacie @channelusername) |
| `--token` | Token używany przez wskazaną grupę botów do wysyłania wiadomości |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |

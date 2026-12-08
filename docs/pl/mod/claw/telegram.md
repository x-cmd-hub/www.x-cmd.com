---
url: /pl/mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Narzędzia do wyszukiwania wiadomości w Telegramie

## Przykłady

Scenariusz: wyślij wiadomość tekstową do czatu Telegram o identyfikatorze mychatid

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

Scenariusz: zbiorczo przejrzyj wiadomości z wierszy 100-200 dla chatid mychatid

```sh
x claw telegram get-msg mychatid 100:200
```

Scenariusz: po przetworzeniu 100 wiadomości zaktualizuj przesunięcie odczytu dla tego chatid

```sh
x claw telegram update-offset mychatid 100
```

Scenariusz: pobierz liczbę nieprzeczytanych dla chatid, aby zdecydować, czy uruchomić agenta

```sh
x claw telegram unread-count mychatid
```

Scenariusz: odczyt warunkowy — pobieraj wiadomości tylko wtedy, gdy wykryto nieprzeczytane (has-unread używa kodu wyjścia 0/1)

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | Pobierz wiadomości według zakresu wierszy |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout) |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | Pokaż wszystkie ostatnie nieprzeczytane wiadomości |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;. |
| [x claw telegram send](#x-claw-telegram-send) | Wysyłaj wiadomości tekstowe, obrazy, pliki i wideo |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane |


### x claw telegram get-msg

Pobierz wiadomości według zakresu wierszy


- **Użycie**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Telegram |
| `#2` | Zakres wierszy (np. 100:200) lub wiersz początkowy |
| `#3` | Numer wiersza końcowego (opcjonalny, używany wraz z wierszem początkowym) |


### x claw telegram unread-count

Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout)


- **Użycie**:

```sh
x claw telegram unread-count <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Telegram |


### x claw telegram recent-msg

Pokaż wszystkie ostatnie nieprzeczytane wiadomości


- **Użycie**:

```sh
x claw telegram recent-msg <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Telegram |


### x claw telegram has-unread

Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;.


- **Przykłady**:

Scenariusz: odpytuj i czytaj tylko wtedy, gdy są nieprzeczytane wiadomości, unikając pustych przebiegów

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **Użycie**:

```sh
x claw telegram has-unread <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Telegram |


### x claw telegram send

Wysyłaj wiadomości tekstowe, obrazy, pliki i wideo


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

Wyślij plik do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

Wyślij wiadomość wideo do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | Wyślij wiadomość tekstową do wskazanego czatu |
| [x claw telegram send --image](#x-claw-telegram-send-image) | Wyślij wiadomość z obrazem do wskazanego czatu |
| [x claw telegram send --file](#x-claw-telegram-send-file) | Wyślij plik do wskazanego czatu |
| [x claw telegram send --video](#x-claw-telegram-send-video) | Wyślij wiadomość wideo do wskazanego czatu |


### x claw telegram send --text

Wyślij wiadomość tekstową do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **Użycie**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości tekstowej |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Telegram |


### x claw telegram send --image

Wyślij wiadomość z obrazem do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **Użycie**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku obrazu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Telegram |


### x claw telegram send --file

Wyślij plik do wskazanego czatu


- **Przykłady**:

Wyślij plik do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **Użycie**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Telegram |


### x claw telegram send --video

Wyślij wiadomość wideo do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość wideo do wskazanego czatu

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Użycie**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku wideo |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Telegram |


### x claw telegram update-offset

Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane


- **Przykłady**:

Scenariusz: oznacz pierwsze 100 wiadomości dla chatid jako przeczytane; następnym razem zacznij od 101

```sh
x claw telegram update-offset mychatid 100
```

- **Użycie**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Telegram |
| `#2` | Numer wiersza, do którego zaktualizować przesunięcie |

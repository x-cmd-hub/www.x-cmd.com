---
url: /pl/mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

Narzędzia do wyszukiwania wiadomości w WeChat

## Przykłady

Scenariusz: wyślij wiadomość tekstową do czatu Weixin o identyfikatorze mychatid

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

Scenariusz: zbiorczo przejrzyj wiadomości z wierszy 100-200 dla chatid mychatid

```sh
x claw weixin get-msg mychatid 100:200
```

Scenariusz: po przetworzeniu 100 wiadomości zaktualizuj przesunięcie odczytu dla tego chatid

```sh
x claw weixin update-offset mychatid 100
```

Scenariusz: pobierz liczbę nieprzeczytanych dla chatid, aby zdecydować, czy uruchomić agenta

```sh
x claw weixin unread-count mychatid
```

Scenariusz: odczyt warunkowy — pobieraj wiadomości tylko wtedy, gdy wykryto nieprzeczytane (has-unread używa kodu wyjścia 0/1)

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | Wysyłaj wiadomości tekstowe, obrazy, pliki i wideo. Uwaga: polecenie `x weixin bot send` nie obsługuje jeszcze `--chatid`, więc wszystkie wiadomości nadal wysyłane są przez jedno konto WeChat; `--chatid` służy claw wyłącznie do oddzielania zapisów wysłanych wiadomości dla poszczególnych czatów. |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | Pobierz historię wysłanych wiadomości dla wskazanego identyfikatora czatu |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | Pobierz wiadomości według zakresu wierszy |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout) |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | Pokaż wszystkie ostatnie nieprzeczytane wiadomości |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;. |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane |


### x claw weixin send

Wysyłaj wiadomości tekstowe, obrazy, pliki i wideo. Uwaga: polecenie `x weixin bot send` nie obsługuje jeszcze `--chatid`, więc wszystkie wiadomości nadal wysyłane są przez jedno konto WeChat; `--chatid` służy claw wyłącznie do oddzielania zapisów wysłanych wiadomości dla poszczególnych czatów.


- **Przykłady**:

Wyślij wiadomość tekstową (--chatid jest używany przez claw wyłącznie do wewnętrznego rozdzielania zapisów)

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

Wyślij wiadomość z obrazem (--chatid jest używany przez claw wyłącznie do wewnętrznego rozdzielania zapisów)

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

Wyślij wiadomość z plikiem (--chatid jest używany przez claw wyłącznie do wewnętrznego rozdzielania zapisów)

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

Wyślij wiadomość wideo (--chatid jest używany przez claw wyłącznie do wewnętrznego rozdzielania zapisów)

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | Wyślij wiadomość tekstową do wskazanego czatu |
| [x claw weixin send --image](#x-claw-weixin-send-image) | Wyślij wiadomość z obrazem do wskazanego czatu |
| [x claw weixin send --file](#x-claw-weixin-send-file) | Wyślij plik do wskazanego czatu |
| [x claw weixin send --video](#x-claw-weixin-send-video) | Wyślij wiadomość wideo do wskazanego czatu |


### x claw weixin send --text

Wyślij wiadomość tekstową do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Użycie**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości tekstowej |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Weixin |


### x claw weixin send --image

Wyślij wiadomość z obrazem do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Użycie**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku obrazu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Weixin |


### x claw weixin send --file

Wyślij plik do wskazanego czatu


- **Przykłady**:

Wyślij plik do wskazanego czatu

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Użycie**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Weixin |


### x claw weixin send --video

Wyślij wiadomość wideo do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość wideo do wskazanego czatu

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Użycie**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku wideo |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID czatu Weixin |


### x claw weixin get-sent

Pobierz historię wysłanych wiadomości dla wskazanego identyfikatora czatu


- **Użycie**:

```sh
x claw weixin get-sent <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Weixin |


### x claw weixin get-msg

Pobierz wiadomości według zakresu wierszy


- **Użycie**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Weixin |
| `#2` | Zakres wierszy (np. 100:200) lub wiersz początkowy |
| `#3` | Numer wiersza końcowego (opcjonalny, używany wraz z wierszem początkowym) |


### x claw weixin unread-count

Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout)


- **Użycie**:

```sh
x claw weixin unread-count <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Weixin |


### x claw weixin recent-msg

Pokaż wszystkie ostatnie nieprzeczytane wiadomości


- **Użycie**:

```sh
x claw weixin recent-msg <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Weixin |


### x claw weixin has-unread

Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;.


- **Przykłady**:

Scenariusz: odpytuj i czytaj tylko wtedy, gdy są nieprzeczytane wiadomości, unikając pustych przebiegów

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Użycie**:

```sh
x claw weixin has-unread <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Weixin |


### x claw weixin update-offset

Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane


- **Przykłady**:

Scenariusz: oznacz pierwsze 100 wiadomości dla chatid jako przeczytane; następnym razem zacznij od 101

```sh
x claw weixin update-offset mychatid 100
```

- **Użycie**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID czatu Weixin |
| `#2` | Numer wiersza, do którego zaktualizować przesunięcie |

---
url: /pl/mod/claw/qywx.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> qywx

Narzędzia do wyszukiwania wiadomości w Qywx

## Przykłady

Scenariusz: wyślij wiadomość tekstową do czatu WeCom o identyfikatorze mychatid

```sh
x claw qywx send --chatid mychatid --text 'hello'
```

Scenariusz: zbiorczo przejrzyj wiadomości z wierszy 100-200 dla chatid mychatid

```sh
x claw qywx get-msg mychatid 100:200
```

Scenariusz: po przetworzeniu 100 wiadomości zaktualizuj przesunięcie odczytu dla tego chatid

```sh
x claw qywx update-offset mychatid 100
```

Scenariusz: pobierz liczbę nieprzeczytanych dla chatid, aby zdecydować, czy uruchomić Agenta

```sh
x claw qywx unread-count mychatid
```

Scenariusz: odczyt warunkowy — pobieraj wiadomości tylko wtedy, gdy wykryto nieprzeczytane (has-unread używa kodu wyjścia 0/1)

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw qywx get-msg](#x-claw-qywx-get-msg) | Pobierz wiadomości według zakresu wierszy |
| [x claw qywx unread-count](#x-claw-qywx-unread-count) | Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout) |
| [x claw qywx recent-msg](#x-claw-qywx-recent-msg) | Pokaż wszystkie ostatnie nieprzeczytane wiadomości |
| [x claw qywx has-unread](#x-claw-qywx-has-unread) | Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;. |
| [x claw qywx send](#x-claw-qywx-send) | Wysyłaj wiadomości tekstowe, obrazy i pliki |
| [x claw qywx update-offset](#x-claw-qywx-update-offset) | Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane |


### x claw qywx get-msg

Pobierz wiadomości według zakresu wierszy


- **Użycie**:

```sh
x claw qywx get-msg <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid WeCom |
| `#2` | Zakres wierszy (np. 100:200) lub wiersz początkowy |
| `#3` | Numer wiersza końcowego (opcjonalny, używany wraz z wierszem początkowym) |


### x claw qywx unread-count

Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout)


- **Użycie**:

```sh
x claw qywx unread-count <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid WeCom |


### x claw qywx recent-msg

Pokaż wszystkie ostatnie nieprzeczytane wiadomości


- **Użycie**:

```sh
x claw qywx recent-msg <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid WeCom |


### x claw qywx has-unread

Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;.


- **Przykłady**:

Scenariusz: odpytuj i czytaj tylko wtedy, gdy są nieprzeczytane, unikając pustych uruchomień

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

- **Użycie**:

```sh
x claw qywx has-unread <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid WeCom |


### x claw qywx send

Wysyłaj wiadomości tekstowe, obrazy i pliki


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

Wyślij plik do wskazanego czatu

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x claw qywx send --text](#x-claw-qywx-send-text) | Wyślij wiadomość tekstową do wskazanego czatu |
| [x claw qywx send --image](#x-claw-qywx-send-image) | Wyślij wiadomość z obrazem do wskazanego czatu |
| [x claw qywx send --file](#x-claw-qywx-send-file) | Wyślij plik do wskazanego czatu |


### x claw qywx send --text

Wyślij wiadomość tekstową do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

- **Użycie**:

```sh
x claw qywx send --text [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości tekstowej |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid WeCom |


### x claw qywx send --image

Wyślij wiadomość z obrazem do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

- **Użycie**:

```sh
x claw qywx send --image [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku obrazu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid WeCom |


### x claw qywx send --file

Wyślij plik do wskazanego czatu


- **Przykłady**:

Wyślij plik do wskazanego czatu

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **Użycie**:

```sh
x claw qywx send --file [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid WeCom |


### x claw qywx update-offset

Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane


- **Przykłady**:

Scenariusz: oznacz pierwsze 100 wiadomości dla chatid jako przeczytane; następnym razem zacznij od 101

```sh
x claw qywx update-offset mychatid 100
```

- **Użycie**:

```sh
x claw qywx update-offset <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid WeCom |
| `#2` | Numer wiersza, do którego zaktualizować przesunięcie |

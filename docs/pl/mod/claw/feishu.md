---
url: /pl/mod/claw/feishu.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> feishu

Narzędzia do wyszukiwania wiadomości w Feishu

## Przykłady

Scenariusz: wyślij wiadomość tekstową do czatu Feishu o identyfikatorze mychatid

```sh
x claw feishu send --chatid mychatid --text 'hello'
```

Scenariusz: zbiorczo przejrzyj wiadomości z wierszy 100-200 dla chatid mychatid

```sh
x claw feishu get-msg mychatid 100:200
```

Scenariusz: po przetworzeniu 100 wiadomości zaktualizuj przesunięcie odczytu dla tego chatid

```sh
x claw feishu update-offset mychatid 100
```

Scenariusz: pobierz liczbę nieprzeczytanych dla chatid, aby zdecydować, czy uruchomić Agenta

```sh
x claw feishu unread-count mychatid
```

Scenariusz: odczyt warunkowy — pobieraj wiadomości tylko wtedy, gdy wykryto nieprzeczytane (has-unread używa kodu wyjścia 0/1)

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw feishu get-msg](#x-claw-feishu-get-msg) | Pobierz wiadomości według zakresu wierszy |
| [x claw feishu unread-count](#x-claw-feishu-unread-count) | Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout) |
| [x claw feishu recent-msg](#x-claw-feishu-recent-msg) | Pokaż wszystkie ostatnie nieprzeczytane wiadomości |
| [x claw feishu has-unread](#x-claw-feishu-has-unread) | Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;. |
| [x claw feishu send](#x-claw-feishu-send) | Wysyłaj wiadomości tekstowe, obrazy i pliki |
| [x claw feishu update-offset](#x-claw-feishu-update-offset) | Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane |


### x claw feishu get-msg

Pobierz wiadomości według zakresu wierszy


- **Użycie**:

```sh
x claw feishu get-msg <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid Feishu |
| `#2` | Zakres wierszy (np. 100:200) lub wiersz początkowy |
| `#3` | Numer wiersza końcowego (opcjonalny, używany wraz z wierszem początkowym) |


### x claw feishu unread-count

Pokaż liczbę nieprzeczytanych wiadomości (wypisuje liczbę na stdout)


- **Użycie**:

```sh
x claw feishu unread-count <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid Feishu |


### x claw feishu recent-msg

Pokaż wszystkie ostatnie nieprzeczytane wiadomości


- **Użycie**:

```sh
x claw feishu recent-msg <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid Feishu |


### x claw feishu has-unread

Sprawdź, czy są nieprzeczytane wiadomości. Kod wyjścia 0 oznacza tak, 1 oznacza nie. Brak wyjścia na stdout; w skryptach użyj kodu wyjścia z if lub &&/&#124;&#124;.


- **Przykłady**:

Scenariusz: odpytuj i czytaj tylko wtedy, gdy są nieprzeczytane, unikając pustych uruchomień

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

- **Użycie**:

```sh
x claw feishu has-unread <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid Feishu |


### x claw feishu send

Wysyłaj wiadomości tekstowe, obrazy i pliki


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

Wyślij plik do wskazanego czatu

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x claw feishu send --text](#x-claw-feishu-send-text) | Wyślij wiadomość tekstową do wskazanego czatu |
| [x claw feishu send --image](#x-claw-feishu-send-image) | Wyślij wiadomość z obrazem do wskazanego czatu |
| [x claw feishu send --file](#x-claw-feishu-send-file) | Wyślij plik do wskazanego czatu |


### x claw feishu send --text

Wyślij wiadomość tekstową do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

- **Użycie**:

```sh
x claw feishu send --text [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości tekstowej |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid Feishu |


### x claw feishu send --image

Wyślij wiadomość z obrazem do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

- **Użycie**:

```sh
x claw feishu send --image [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku obrazu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid Feishu |


### x claw feishu send --file

Wyślij plik do wskazanego czatu


- **Przykłady**:

Wyślij plik do wskazanego czatu

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Użycie**:

```sh
x claw feishu send --file [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid Feishu |


### x claw feishu update-offset

Zaktualizuj przesunięcie odczytu do wskazanego numeru wiersza, oznaczając wiadomości do tej linii jako przeczytane


- **Przykłady**:

Scenariusz: oznacz pierwsze 100 wiadomości dla chatid jako przeczytane; następnym razem zacznij od 101

```sh
x claw feishu update-offset mychatid 100
```

- **Użycie**:

```sh
x claw feishu update-offset <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | chatid Feishu |
| `#2` | Numer wiersza, do którego zaktualizować przesunięcie |

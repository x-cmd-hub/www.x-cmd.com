---
url: /pl/mod/feishu/abot.md
---
# x feishu abot

Wysyłaj wiadomości i zarządzaj usługą nasłuchu za pomocą inteligentnego bota Feishu

## Przykłady

Wysyłaj wiadomości tekstowe za pomocą inteligentnego bota

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Odpowiedz na wskazaną wiadomość za pomocą inteligentnego bota

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Dodaj reakcję emoji do wskazanej wiadomości

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Usuń reakcję emoji z określonej wiadomości

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

Uruchom usługę nasłuchu inteligentnego bota

```sh
x feishu abot service start
```

Pokaż ścieżkę pliku danych dla wskazanego czatu

```sh
x feishu abot data which <chat_id>
```

Pobierz podstawowe informacje o bieżącej aplikacji

```sh
x feishu abot info
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Pobierz podstawowe informacje o aplikacji Feishu |
| [x feishu abot send](#x-feishu-abot-send) | Wysyłaj wiadomości za pomocą inteligentnego bota Feishu |
| [x feishu abot reply](#x-feishu-abot-reply) | Odpowiedz na wskazaną wiadomość za pomocą inteligentnego bota Feishu |
| [x feishu abot reaction](#x-feishu-abot-reaction) | Zarządzaj reakcjami emoji w wiadomościach |
| [x feishu abot service](#x-feishu-abot-service) | Zarządzaj usługą nasłuchu inteligentnego bota |
| [x feishu abot data](#x-feishu-abot-data) | Zarządzaj plikami danych inteligentnego bota |


### x feishu abot info

Pobierz podstawowe informacje o aplikacji Feishu



::: tip app_id to unikalny identyfikator aplikacji Feishu (format: cli_xxxxx), uzyskiwany podczas tworzenia aplikacji na platformie otwartej Feishu
Pominięcie --appid używa me, co jest równoważne zapytaniu o aktualnie skonfigurowaną aplikację

Zapytania o inne aplikacje wymagają zakresu „Get app info” (admin:app.info:readonly)
:::

::: tip open_id (domyślnie) — identyfikuje użytkownika w bieżącej aplikacji; ten sam użytkownik ma różne open_id w różnych aplikacjach
--id_type określa typ identyfikatora dla pól użytkownika w odpowiedzi (np. creator_id, owner_id)


union_id — identyfikuje użytkownika wśród aplikacji tego samego dostawcy, przydatne do łączenia tego samego użytkownika między aplikacjami

user_id — identyfikuje użytkownika w obrębie tenanta; wspólny dla wszystkich aplikacji tenanta (wymaga zakresu contact:user.employee_id:readonly)

W większości przypadków pozostaw domyślny open_id; zmieniaj tylko wtedy, gdy musisz powiązać użytkowników między aplikacjami lub tenantami
:::


- **Przykłady**:

Pobierz informacje o bieżącej aplikacji (równoważne --appid me)

```sh
x feishu abot info
```

Pobierz informacje o konkretnej aplikacji

```sh
x feishu abot info --appid <app_id>
```

- **Użycie**:

```sh
x feishu abot info [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | Identyfikator aplikacji (domyślnie me, bieżąca aplikacja) |
| `--lang` &lt;lang&gt; |  | Język (zh_cn / en_us / ja_jp, domyślnie zh_cn) |
| `--id_type` &lt;id_type&gt; |  | Typ identyfikatora użytkownika (open_id / union_id / user_id, domyślnie open_id) |


### x feishu abot send

Wysyłaj wiadomości za pomocą inteligentnego bota Feishu


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Wyślij plik do wskazanego czatu

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Wyślij kartę Markdown z pliku (pełny Markdown, w tym bloki kodu i tabele)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | Wyślij wiadomości tekstowe do wskazanego czatu |
| [x feishu abot send --image](#x-feishu-abot-send-image) | Wyślij wiadomości z obrazami do wskazanego czatu |
| [x feishu abot send --file](#x-feishu-abot-send-file) | Wyślij pliki do wskazanego czatu |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Wyślij wiadomość jako kartę Markdown (interaktywna karta Feishu Schema 2.0, obsługuje pełny Markdown, w tym bloki kodu i tabele) |


### x feishu abot send --text

Wyślij wiadomości tekstowe do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość tekstową do wskazanego czatu

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Z --messageid odpowiada na tę wiadomość zamiast ją wysyłać

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

Wyślij wiadomość tekstową i zapisz ją w pliku danych

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Użycie**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Identyfikator czatu |
| `--messageid` &lt;message_id&gt; |  | ID wiadomości docelowej; gdy ustawione, wysyła jako odpowiedź na tę wiadomość (używa reply API; --chatid można pominąć) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--fp` | Zapisz zawartość wysłanej wiadomości do pliku danych |


### x feishu abot send --image

Wyślij wiadomości z obrazami do wskazanego czatu


- **Przykłady**:

Wyślij wiadomość z obrazem do wskazanego czatu

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Wyślij obraz i zapisz go w pliku danych

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Użycie**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Identyfikator czatu |
| `--messageid` &lt;message_id&gt; |  | ID wiadomości docelowej; gdy ustawione, wysyła jako odpowiedź na tę wiadomość (używa reply API; --chatid można pominąć) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--fp` | Zapisz lokalną kopię obrazu i zapisz jeją ścieżkę w pliku danych |


### x feishu abot send --file

Wyślij pliki do wskazanego czatu


- **Przykłady**:

Wyślij plik do wskazanego czatu

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Wyślij plik i zapisz go w pliku danych

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Użycie**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Identyfikator czatu |
| `--messageid` &lt;message_id&gt; |  | ID wiadomości docelowej; gdy ustawione, wysyła jako odpowiedź na tę wiadomość (używa reply API; --chatid można pominąć) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--fp` | Zapisz lokalną kopię pliku i zapisz jeją ścieżkę w pliku danych |


### x feishu abot send --card

Wyślij wiadomość jako kartę Markdown (interaktywna karta Feishu Schema 2.0, obsługuje pełny Markdown, w tym bloki kodu i tabele)


- **Przykłady**:

Wyślij plik Markdown jako kartę (najczęstszy przypadek)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

Wyślij jednowierszowy ciąg Markdown (obsługuje pogrubienie, linki i emoji)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

Przekaż wyjście polecenia ze stdin jako treść karty

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Użycie**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Identyfikator czatu |
| `--messageid` &lt;message_id&gt; |  | ID wiadomości docelowej; gdy ustawione, wysyła jako odpowiedź na tę wiadomość (używa reply API; --chatid można pominąć) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | Odczytaj zawartość Markdown z pliku |
| `--fp` | Zapisz zawartość wysłanej karty do pliku danych |
| `-j`, `--json` | Wyświetl surową odpowiedź JSON z API Feishu |


### x feishu abot reply

Odpowiedz na wskazaną wiadomość za pomocą inteligentnego bota Feishu


- **Przykłady**:

Odpowiedz na wskazaną wiadomość

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Odpowiedz na wskazaną wiadomość w formie wątku

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Użycie**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Odpowiedz treścią tekstową (obsługuje Markdown) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID wiadomości, na którą odpowiedzieć |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--thread` | Odpowiedz w formacie wątku |
| `-j`, `--json` | Wyświetl surową odpowiedź JSON z API Feishu |


### x feishu abot reaction

Zarządzaj reakcjami emoji w wiadomościach



::: tip Dostępne wartości emoji_type znajdziesz w referencji emoji Feishu:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

Popularne wartości: SMILE, THUMBSUP, DONE, OK, HEART itd.

add zwraca reaction_id wymagany przez rm; możesz usunąć tylko reakcje dodane przez siebie
:::


- **Przykłady**:

Dodaj reakcję THUMBSUP do wskazanej wiadomości

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Usuń wskazaną reakcję emoji z wiadomości

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | Dodaj reakcję emoji do wskazanej wiadomości |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | Usuń reakcję emoji z określonej wiadomości |


### x feishu abot reaction add

Dodaj reakcję emoji do wskazanej wiadomości


- **Przykłady**:

Dodaj reakcję THUMBSUP do wskazanej wiadomości

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Dodaj reakcję SMILE do wskazanej wiadomości

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Użycie**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Typ emoji (np. SMILE, THUMBSUP, DONE) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID wiadomości docelowej |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-j`, `--json` | Wyświetl surową odpowiedź JSON z API Feishu |


### x feishu abot reaction rm

Usuń reakcję emoji z określonej wiadomości


- **Przykłady**:

Usuń wskazaną reakcję emoji z wiadomości

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Użycie**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID reakcji do usunięcia (zwracane przez reaction add) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID wiadomości docelowej |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-j`, `--json` | Wyświetl surową odpowiedź JSON z API Feishu |


### x feishu abot service

Zarządzaj usługą nasłuchu inteligentnego bota



::: tip Istnieją dwa tryby nasłuchiwania:
1. --admin — Tryb czatu prywatnego (domyślnie), nasłuchuje prywatnych rozmów między twórcą bota a botem

   Pierwsze uruchomienie wymaga skonfigurowania owner chat_id, nazwa usługi: x-feishu-admin-listener

   Polecenie konfiguracji: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Tryb czatu grupowego

   Bez chat_id: automatycznie pobiera listę wszystkich grup i nasłuchuje każdej z nich, nazwa usługi: x-feishu-group-listener

   Z chat_id: nasłuchuje wskazanej grupy, nazwa usługi: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
Jak uzyskać chat_id: strona -&gt; Ustawienia w prawym górnym rogu -&gt; Na dole, aby znaleźć
:::


- **Przykłady**:

Uruchom usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service start
```

Uruchom w trybie czatu prywatnego

```sh
x feishu abot service start --admin
```

Uruchom w trybie czatu grupowego i nasłuchuj wszystkich grup

```sh
x feishu abot service start --group
```

Uruchom w trybie czatu grupowego i nasłuchuj wiadomości wskazanej grupy

```sh
x feishu abot service start --group <chat_id>
```

Zatrzymaj usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service stop
```

Zatrzymaj usługę nasłuchu w trybie czatu grupowego

```sh
x feishu abot service stop --group
```

Sprawdź stan usługi nasłuchu (tryb prywatnego czatu)

```sh
x feishu abot service status
```

Sprawdź stan usługi trybu czatu grupowego

```sh
x feishu abot service status --group
```

Uruchom ponownie usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service restart
```

Pokaż dzienniki usługi dla wskazanego czatu

```sh
x feishu abot service log <chat_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | Uruchom usługę nasłuchu inteligentnego bota |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | Zatrzymaj usługę nasłuchu inteligentnego bota |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | Uruchom ponownie usługę nasłuchu inteligentnego bota |
| [x feishu abot service status](#x-feishu-abot-service-status) | Pokaż status usługi nasłuchu inteligentnego bota |
| [x feishu abot service log](#x-feishu-abot-service-log) | Pokaż dzienniki usługi nasłuchu inteligentnego bota |


### x feishu abot service start

Uruchom usługę nasłuchu inteligentnego bota


- **Przykłady**:

Uruchom usługę nasłuchu inteligentnego bota (tryb czatu prywatnego)

```sh
x feishu abot service start
```

Uruchom w trybie czatu prywatnego

```sh
x feishu abot service start --admin
```

Uruchom w trybie czatu grupowego i nasłuchuj wszystkich grup

```sh
x feishu abot service start --group
```

Uruchom w trybie czatu grupowego i nasłuchuj wiadomości wskazanej grupy

```sh
x feishu abot service start --group <chat_id>
```

- **Użycie**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--group` |  | Uruchom w trybie czatu grupowego; jeśli chat_id nie jest podane, nasłuchuje wszystkich grup |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--admin` | Uruchom w trybie czatu prywatnego |


### x feishu abot service stop

Zatrzymaj usługę nasłuchu inteligentnego bota


- **Przykłady**:

Zatrzymaj usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service stop
```

Zatrzymaj usługę nasłuchu w trybie czatu prywatnego

```sh
x feishu abot service stop --admin
```

Zatrzymaj usługę nasłuchu w trybie czatu grupowego

```sh
x feishu abot service stop --group
```

Zatrzymaj usługę nasłuchu dla wskazanej grupy

```sh
x feishu abot service stop --group <chat_id>
```

- **Użycie**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--group` |  | Zatrzymaj usługę nasłuchu w trybie czatu grupowego |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--admin` | Zatrzymaj usługę nasłuchu w trybie czatu prywatnego |


### x feishu abot service restart

Uruchom ponownie usługę nasłuchu inteligentnego bota


- **Przykłady**:

Uruchom ponownie usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service restart
```

Uruchom ponownie w trybie czatu prywatnego

```sh
x feishu abot service restart --admin
```

Uruchom ponownie w trybie czatu grupowego

```sh
x feishu abot service restart --group
```

Uruchom ponownie w trybie czatu grupowego dla wskazanej grupy

```sh
x feishu abot service restart --group <chat_id>
```

- **Użycie**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--group` |  | Uruchom ponownie w trybie czatu grupowego |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--admin` | Uruchom ponownie w trybie czatu prywatnego |


### x feishu abot service status

Pokaż status usługi nasłuchu inteligentnego bota


- **Przykłady**:

Sprawdź stan usługi nasłuchu (tryb prywatnego czatu)

```sh
x feishu abot service status
```

Sprawdź stan usługi trybu prywatnego czatu

```sh
x feishu abot service status --admin
```

Sprawdź stan usługi trybu czatu grupowego

```sh
x feishu abot service status --group
```

Sprawdź stan usługi nasłuchu dla wskazanej grupy

```sh
x feishu abot service status --group <chat_id>
```

- **Użycie**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--group` |  | Sprawdź stan usługi trybu czatu grupowego |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--admin` | Sprawdź stan usługi trybu prywatnego czatu |


### x feishu abot service log

Pokaż dzienniki usługi nasłuchu inteligentnego bota


- **Użycie**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator czatu, uzyskiwany przez `x feishu group ls` |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-n` | Pokaż ostatnie n wierszy |
| `-f` | Śleduj wyjście dziennika |


### x feishu abot data

Zarządzaj plikami danych inteligentnego bota


- **Przykłady**:

Pokaż ścieżkę pliku danych dla wskazanego czatu

```sh
x feishu abot data which <chat_id>
```

Wyświetl zapisy wysłanych wiadomości

```sh
x feishu abot data get <chat_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | Wyświetl zapisy wysłanych wiadomości |


### x feishu abot data get

Wyświetl zapisy wysłanych wiadomości


- **Przykłady**:

Wyświetl zapisy wysłanych wiadomości dla wskazanego czatu

```sh
x feishu abot data get <chat_id>
```

- **Użycie**:

```sh
x feishu abot data get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator czatu |

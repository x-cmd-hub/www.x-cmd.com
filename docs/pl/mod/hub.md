---
url: /pl/mod/hub.md
---
# x hub

`hub` to narzędzie do zarządzania skryptami oparte na usłudze chmurowej x-cmd, zaprojektowane, aby pomóc użytkownikom zbudować osobistą przestrzeń chmurową na skrypty.

Umożliwia bezpieczne szyfrowane przechowywanie skryptów w chmurze, dzięki czemu są łatwo dostępne, można je uruchamiać i udostępniać między urządzeniami.


::: tip
Agenci AI mogą bezpośrednio uruchomić `x hub login`, aby uzyskać adres logowania, a następnie wysłać ten adres użytkownikowi do autoryzacji w jego przeglądarce
:::

::: tip
Do korzystania z modułu hub wymagane jest konto x-cmd hub. Obsługiwane jest logowanie przez GitHub lub WeChat.
:::


## Przykłady

Zaloguj się na konto Hub; agenci AI mogą uruchomić to bezpośrednio i wysłać wynikowy adres URL użytkownikowi do autoryzacji

```sh
x hub login
```

Wyślij lokalny plik example.txt do chmury me:example.txt i ustaw go jako plik publiczny

```sh
x hub file put --public example.txt
```

Przeszukać bazę wiedzy w poszukiwaniu odpowiedzi na pytanie.

```sh
x hub rag ask "x-cmd 如何使用"
```

Prześlij plik lokalny do chmury

```sh
x hub file put <local_path> <remote_path>
```

Pobierz plik z chmury

```sh
x hub file get <remote_path>
```

Wypisz pliki w określonym katalogu chmury, domyślnie katalog główny

```sh
x hub file ls [<path>]
```

Wyświetl zawartość pliku w chmurze

```sh
x hub file cat [<username>:]<path>
```

Utwórz link udostępniania pliku

```sh
x hub share <remote_path>
```

Przeszukaj bazę wiedzy w poszukiwaniu pytania

```sh
x hub rag ask <question>
```

Prześlij plik do osobistej bazy wiedzy

```sh
x hub rag upload <file>
```

Skompiluj skrypt w chmurze do pliku binarnego

```sh
x hub cc <file>
```

Pokaż informacje o koncie i wykorzystanie pamięci

```sh
x hub info
```

Ustaw plik jako publiczny

```sh
x hub access set --public <path>
```

Wypisz wszystkie dostępne szablony Skill

```sh
x hub site skill ls
```

Utwórz stronę AI z szablonu Skill

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## Wprowadzenie



Moduł hub pomaga użytkownikom łatwo zarządzać przechowywaniem plików w chmurze za pośrednictwem usługi chmurowej x-cmd, a polecenie `x` w x-cmd pozwala uruchamiać skrypty chmurowe.


- Podwójne szyfrowanie plików chroni prywatność użytkownika — nawet serwer nie ma dostępu do danych.
- Operacje na plikach w stylu posix ułatwiają start osobom znającym polecenia takie jak `ls/cat`.
- Obsługa udostępniania plików — użytkownicy mogą udostępniać pliki chmurowe innym.



## Typowe funkcje — zarządzanie plikami chmurowymi i udostępnianie



Moduł hub opiera się na projekcie zarządzania plikami w stylu posix, dzięki czemu realizuje funkcje zarządzania plikami.


1. **Operacje na plikach w stylu posix**: dziedzicząc polecenia posix takie jak `ls/cat/rm`, użytkownicy mogą zarządzać plikami chmurowymi za pomocą tych poleceń, co przypomina zarządzanie plikami lokalnymi.
2. **Przesyłanie i pobieranie plików**: użytkownicy mogą przesyłać i pobierać pliki chmurowe poleceniem `put/download`. Dostępna jest także funkcja `eput`, która umożliwia przesyłanie plików z szyfrowaniem.
3. **Bezpieczniejsze udostępnianie plików**: pliki są przesyłane w formie zaszyfrowanej w całym procesie, a odszyfrowywane po stronie klienta po pobraniu. (Dotyczy tylko plików wgranych z szyfrowaniem)
4. **Linkowanie plików**: unikalna składnia linków, która nie wymaga wgrywania plików na serwer chmurowy x-cmd. Serwer x-cmd zapisuje jedynie adres URL pliku użytkownika w chmurze. Gdy plik ma zostać wykonany, hub automatycznie pobiera go na podstawie adresu URL, a następnie uruchamia.



## Zapewnienie bezpieczeństwa informacji użytkownika



W `x hub` bezpieczeństwo informacji opiera się przede wszystkim na zarządzaniu kluczami i bezpieczeństwie plików:


1. **Bezpieczeństwo plików**: przy użyciu funkcji `eput` x-cmd stosuje szyfrowanie end-to-end, aby zaszyfrować pliki użytkownika przed wysłaniem ich do chmury. x-cmd nie otrzymuje na chmurze żadnych plików w postaci jawnej.
2. **Zarządzanie kluczami**: w procesie szyfrowania end-to-end x-cmd generuje po stronie klienta parę kluczy i szyfruje je przed wysłaniem do chmury. Gdy użytkownik zmienia urządzenie, może pobrać zaszyfrowaną parę kluczy bezpośrednio z chmury x-cmd i użyć jej po odszyfrowaniu hasłem wprowadzonym lokalnie.



> Przy pierwszym użyciu funkcji `eput` x-cmd poprosi użytkownika o hasło chroniące jego klucz. Po zmianie urządzenia użytkownicy nie muszą martwić się o przesyłanie pierwotnego klucza. Mogą dalej zarządzać plikami w chmurze x-cmd, wpisując ustawione hasło.



PS. Pamiętaj jednak, że jeśli zapomnisz hasła do klucza prywatnego i jednocześnie zgubisz plik z kluczem prywatnym w postaci jawnej, twoich plików nie da się odszyfrować. Postaraj się więc jak najlepiej zapamiętać hasło.



## Zarządzanie kontem x-cmd i mechanizm nazw użytkownika



Modułu hub można także używać do zarządzania informacjami o koncie x-cmd. x-cmd obsługuje logowanie przez GitHub i WeChat. Przy pierwszym logowaniu automatycznie utworzymy dla ciebie konto. Po zalogowaniu możesz korzystać z funkcji zarządzania plikami w chmurze hub.



Moduł hub ma również mechanizm nazw użytkownika. Swoją nazwę użytkownika możesz zobaczyć za pomocą `account`. Domyślna nazwa użytkownika to `u-<user id>`. Jeśli chcesz ją zmienić, użyj `account rename`. Prefiks nazwy użytkownika jest stały: `u-`.



Dla bieżącego użytkownika x-cmd pozwala użyć `me` zamiast nazwy użytkownika. Na przykład `file cat me:example.txt` pozwala zobaczyć zawartość pliku chmurowego example.txt zapisanego w x-cmd.



## Integracja z x-cmd



Moduł hub jest ściśle zintegrowany z x-cmd. Użytkownicy mogą uruchamiać pliki chmurowe, używając polecenia `x` w formacie `<nazwa_użytkownika|alias>:<ścieżka_pliku>`. Na przykład `x me:example.sh` uruchamia plik chmurowy example.sh.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub file](/pl/mod/hub/file.md) | Zarządzanie plikami — przesyłanie, pobieranie i przeglądanie plików w chmurze |
| [x hub share](/pl/mod/hub/share.md) | Zarządzanie linkami udostępniania plików w chmurze (domyślnie: utwórz).

Gdy nazwa pliku kończy się na .zip, backend automatycznie rozpakowuje go do udostępnienia wielu plików; w przeciwnym razie tworzone jest udostępnienie pojedynczego pliku. |
| [x hub rag](/pl/mod/hub/rag.md) | Baza wiedzy RAG — przeszukiwanie, przesyłanie i zarządzanie osobistymi dokumentami wiedzy |
| [x hub ai](/pl/mod/hub/ai.md) | Usługi czatu AI i agentów |
| [x hub cc](/pl/mod/hub/cc.md) | Skompiluj skrypty w chmurze do plików binarnych (obsługuje Go, Gop, Zig), domyślnie pobiera do bieżącego katalogu |
| [x hub login](/pl/mod/hub/login.md) | Logowanie / rejestracja konta |
| [x hub account](/pl/mod/hub/account.md) | Zarządzanie kontem — przegląd informacji, zmiana nazwy, powiązanie, upgrade planu |
| [x hub access](/pl/mod/hub/access.md) | Kontrola dostępu — ustaw pliki jako publiczne lub przyznaj dostęp wybranym użytkownikom |
| [x hub org](/pl/mod/hub/org.md) | Zarządzanie organizacjami — twórz/usuń organizacje, zarządzaj członkami |
| [x hub keypair](/pl/mod/hub/keypair.md) | Zarządzanie kluczami — generuj, przesyłaj, pobieraj pary kluczy szyfrowania |
| [x hub site](/pl/mod/hub/site.md) | Strona AI — wyszukuj szablony Skill, twórz i zarządzaj stronami internetowymi generowanymi przez AI |
| [x hub logout](/pl/mod/hub/logout.md) | Wyloguj się, usuń lokalny token i klucze |
| [x hub info](/pl/mod/hub/info.md) | Pokaż informacje o koncie (nazwa, region, e-mail, plan, wykorzystanie pamięci) |
| [x hub bind](/pl/mod/hub/bind.md) | Przypisz e-mail do powiadomień i logowania e-mailem |
| [x hub _advise](/pl/mod/hub/_advise.md) | Polecenie tylko do uzupełniania, bez efektu przy bezpośrednim wywołaniu |

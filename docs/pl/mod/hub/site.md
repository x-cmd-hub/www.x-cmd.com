---
url: /pl/mod/hub/site.md
---
# x hub site

Strona AI — wyszukuj szablony Skill, twórz i zarządzaj stronami internetowymi generowanymi przez AI


::: tip Hub Site Phase 2 używa modelu Page→Entry (dodawanie przyrostowe): szablon (HTML/CSS) + dane (tablica wpisów) + obrazy.
Typowy przepływ pracy agenta AI:
1. Uruchom `x hub site skill ls`, aby pobrać dostępne szablony Skill
2. Uruchom `x hub site skill info <skillId>`, aby pobrać prompt Skill (content), entrySchema oraz URL przykładowego HTML
3. Na podstawie promptu Skill wygeneruj stronę HTML w jednym pliku (lub ZIP zawierający index.html)
4. (Opcjonalnie) Zbuduj JSON templateSchema zgodnie z pageSchema i przekaż go przez `--data`
5. Uruchom `x hub site create --skill <skillId> --title <title> [--data <json>] <file>`, aby utworzyć Page
6. Odczytaj Share URL z wyniku i pokaż go użytkownikowi
7. Później dodawaj treść przez `x hub site entry add`; przesyłaj obrazy przez `x hub site media upload`; zastępuj szablony przez `x hub site template update`



Uwagi:
- Maksymalnie 5MB na plik szablonu/obrazu; 256KB na JSON wpisu; 50MB na pakiet ZIP do udostępniania
- Limity: 10/min create page, 20/min operacji na wpisach lub mediach, 5/min wymiany szablonu
- Pola systemowe wpisu (entryId/createdAt/updatedAt) generuje serwer; przesłane wartości są ignorowane
- Nazwy plików szablonów muszą być płaskie; `/`, `\`, `..` są zabronione
:::

::: tip Wymagania dotyczące pliku ZIP: jeśli przesyłasz ZIP, musi on zawierać index.html jako stronę wejściową.
Pojedyncze pliki HTML można przesyłać bezpośrednio, bez pakowania.
:::

::: tip Parametr `--data` w `site create` i `site template update` pełni rolę templateSchema
(ciągu JSON) dla metadanych szablonu strony; jest opcjonalny. Pola wpisu przekazuje się przez

`site entry add --field key=value` i muszą odpowiadać entrySchema danego Skill.
:::


## Przykłady

Wypisz wszystkie dostępne szablony Skill

```sh
x hub site skill ls
```

Pokaż szczegóły Skill &lt;skillId&gt; (w tym prompt i schemat)

```sh
x hub site skill info <skillId>
```

Utwórz witrynę (Page) z użyciem szablonu Skill, przesyłając plik HTML/ZIP

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Wypisz wszystkie witryny

```sh
x hub site ls
```

Pokaż szczegóły witryny i liczbę wpisów

```sh
x hub site info <siteId>
```

Dodaj wpis do witryny &lt;siteId&gt;

```sh
x hub site entry add <siteId> --field text=<hello>
```

Wypisz wszystkie wpisy witryny &lt;siteId&gt;

```sh
x hub site entry ls <siteId>
```

Prześlij obraz do witryny i zwróć ścieżkę względną do użycia we wpisach

```sh
x hub site media upload <siteId> <image>
```

Zastąp pliki szablonu witryny (z zachowaniem wszystkich danych wpisów)

```sh
x hub site template update <siteId> <file>
```

Usuń witrynę &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | Zapytaj o dostępne szablony Skill. Skill definiuje prompt AI (content), schemat strony (pageSchema)

i schemat wpisów (entrySchema) dla danego typu strony. Typowe Skills to dzienniki, CV, portfolio itp.

Przed utworzeniem Page musisz wybrać Skill. |
| [x hub site create](#x-hub-site-create) | Utwórz Page, przesyłając wygenerowany przez AI plik szablonu HTML/ZIP i tworząc link do udostępnienia.

Najpierw musisz wybrać szablon Skill za pomocą `x hub site skill ls/info`.

Po sukcesie zwraca ID strony i adres udostępnienia. Po utworzeniu dane dodaje się przez `site entry add`. |
| [x hub site ls](#x-hub-site-ls) | Wypisz wszystkie Pages bieżącego użytkownika, zwracając ID, tytuł, Skill, adres udostępnienia i czas ostatniej aktualizacji |
| [x hub site info](#x-hub-site-info) | Pokaż szczegóły witryny, zwracając:
- Podstawowe informacje (ID, tytuł, Skill, adres udostępnienia)
- templateSchema: konfiguracja szablonu strony (widoczna tylko, jeśli ustawiona przy tworzeniu)
- entryCount: łączna liczba wpisów w Page
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | Usuń witrynę. Usunięcie logiczne, link udostępniania natychmiast przestanie działać. Tej operacji nie można cofnąć. |
| [x hub site template](#x-hub-site-template) | Zarządzaj plikami szablonu strony (HTML/CSS itd.). Zastąpienie szablonu nie wpływa na istniejące wpisy. |
| [x hub site entry](#x-hub-site-entry) | Zarządzaj wpisami strony (przyrostowymi rekordami danych). Każdy wpis jest zgodny z entrySchema danego Skill,

zawiera główne pola skillu (np. text, mood, images) oraz własne pola; pola systemowe entryId/createdAt/updatedAt generuje serwer. |
| [x hub site media](#x-hub-site-media) | Zarządzaj zasobami obrazów strony. Przesłane obrazy zwracają ścieżkę względną do odwołań w polach images wpisów lub w szablonach.

Dozwolone są tylko jpeg/png/gif/webp (SVG jest zablokowane ze względu na ryzyko XSS). |


### x hub site skill

Zapytaj o dostępne szablony Skill. Skill definiuje prompt AI (content), schemat strony (pageSchema)

i schemat wpisów (entrySchema) dla danego typu strony. Typowe Skills to dzienniki, CV, portfolio itp.

Przed utworzeniem Page musisz wybrać Skill.


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | Wypisz wszystkie dostępne szablony Skill, zwracając ID, nazwę, opis i kategorię |
| [x hub site skill info](#x-hub-site-skill-info) | Pokaż szczegóły Skill, zwracając:
- content: prompt AI sterujący generowaniem strony
- schema: obejmuje pageSchema (konfigurację strony) i entrySchema (ograniczenia pól wpisu z required, systemFields, properties)
- exampleHtmlUrl: URL przykładowego HTML jako wzorzec stylu |


### x hub site skill ls

Wypisz wszystkie dostępne szablony Skill, zwracając ID, nazwę, opis i kategorię


- **Przykłady**:

Wypisz wszystkie dostępne szablony Skill

```sh
x hub site skill ls
```

Wypisz wszystkie szablony Skill w formacie JSON

```sh
x hub site skill ls --json
```

- **Użycie**:

```sh
x hub site skill ls
```

### x hub site skill info

Pokaż szczegóły Skill, zwracając:
- content: prompt AI sterujący generowaniem strony
- schema: obejmuje pageSchema (konfigurację strony) i entrySchema (ograniczenia pól wpisu z required, systemFields, properties)
- exampleHtmlUrl: URL przykładowego HTML jako wzorzec stylu


- **Przykłady**:

Pokaż szczegóły Skill &lt;skillId&gt; (w tym prompt AI i schemat)

```sh
x hub site skill info <skillId>
```

- **Użycie**:

```sh
x hub site skill info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Skill ID (z skill ls) |


### x hub site create

Utwórz Page, przesyłając wygenerowany przez AI plik szablonu HTML/ZIP i tworząc link do udostępnienia.

Najpierw musisz wybrać szablon Skill za pomocą `x hub site skill ls/info`.

Po sukcesie zwraca ID strony i adres udostępnienia. Po utworzeniu dane dodaje się przez `site entry add`.


- **Przykłady**:

Utwórz Page z użyciem szablonu Skill, przesyłając plik szablonu

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Utwórz Page z templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Użycie**:

```sh
x hub site create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka lokalnego pliku HTML lub ZIP. Prześlij HTML bezpośrednio lub spakuj wiele plików do ZIP (musi zawierać index.html). Maksymalnie 5MB. |


### x hub site ls

Wypisz wszystkie Pages bieżącego użytkownika, zwracając ID, tytuł, Skill, adres udostępnienia i czas ostatniej aktualizacji


- **Przykłady**:

Wypisz wszystkie witryny

```sh
x hub site ls
```

Wypisz wszystkie witryny w formacie JSON

```sh
x hub site ls --json
```

- **Użycie**:

```sh
x hub site ls|list
```

### x hub site info

Pokaż szczegóły witryny, zwracając:
- Podstawowe informacje (ID, tytuł, Skill, adres udostępnienia)
- templateSchema: konfiguracja szablonu strony (widoczna tylko, jeśli ustawiona przy tworzeniu)
- entryCount: łączna liczba wpisów w Page
- createdAt / updatedAt


- **Przykłady**:

Pokaż szczegóły witryny i liczbę wpisów

```sh
x hub site info <siteId>
```

- **Użycie**:

```sh
x hub site info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny (z `x hub site ls`) |


### x hub site rm

Usuń witrynę. Usunięcie logiczne, link udostępniania natychmiast przestanie działać. Tej operacji nie można cofnąć.


- **Przykłady**:

Usuń witrynę &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **Użycie**:

```sh
x hub site rm|delete <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |


### x hub site template

Zarządzaj plikami szablonu strony (HTML/CSS itd.). Zastąpienie szablonu nie wpływa na istniejące wpisy.


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Zastąp pliki szablonu strony (z zachowaniem wszystkich danych wpisów). Można dołączyć zaktualizowany templateSchema.

Nazwa pola FormData to nazwa pliku szablonu (index.html, style.css itd.); separatory ścieżki są zabronione. |


### x hub site template update

Zastąp pliki szablonu strony (z zachowaniem wszystkich danych wpisów). Można dołączyć zaktualizowany templateSchema.

Nazwa pola FormData to nazwa pliku szablonu (index.html, style.css itd.); separatory ścieżki są zabronione.


- **Przykłady**:

Zastąp szablon witryny, zachowując wpisy

```sh
x hub site template update <siteId> <file>
```

Zastąp szablon i zaktualizuj templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Użycie**:

```sh
x hub site template update <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |
| `#2` | Ścieżka nowego pliku szablonu HTML/ZIP (wymagany index.html). Maksymalnie 5MB. |


### x hub site entry

Zarządzaj wpisami strony (przyrostowymi rekordami danych). Każdy wpis jest zgodny z entrySchema danego Skill,

zawiera główne pola skillu (np. text, mood, images) oraz własne pola; pola systemowe entryId/createdAt/updatedAt generuje serwer.


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Dodaj wpis do strony. Pola przekazuj przez `--field key=value` (powtarzalne);

pola muszą odpowiadać entrySchema Skill. |
| [x hub site entry ls](#x-hub-site-entry-ls) | Wypisz wszystkie wpisy strony (najnowsze wg createdAt) |
| [x hub site entry update](#x-hub-site-entry-update) | Częściowo zaktualizuj wpis (scalany z oryginałem). pól systemowych (entryId/createdAt) nie można nadpisać; updatedAt jest odświeżany. |
| [x hub site entry rm](#x-hub-site-entry-rm) | Usuń wpis |


### x hub site entry add

Dodaj wpis do strony. Pola przekazuj przez `--field key=value` (powtarzalne);

pola muszą odpowiadać entrySchema Skill.


- **Przykłady**:

Dodaj wpis z text=hello

```sh
x hub site entry add <siteId> --field text=hello
```

Dodaj wpis z wieloma polami

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Użycie**:

```sh
x hub site entry add|create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |


### x hub site entry ls

Wypisz wszystkie wpisy strony (najnowsze wg createdAt)


- **Przykłady**:

Wypisz wszystkie wpisy witryny

```sh
x hub site entry ls <siteId>
```

Wypisz wpisy w formacie JSON

```sh
x hub site entry ls --json <siteId>
```

- **Użycie**:

```sh
x hub site entry ls|list <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |


### x hub site entry update

Częściowo zaktualizuj wpis (scalany z oryginałem). pól systemowych (entryId/createdAt) nie można nadpisać; updatedAt jest odświeżany.


- **Przykłady**:

Zaktualizuj pole mood wskazanego wpisu

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Użycie**:

```sh
x hub site entry update <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |
| `#2` | ID wpisu |


### x hub site entry rm

Usuń wpis


- **Przykłady**:

Usuń wskazany wpis

```sh
x hub site entry rm <siteId> <entryId>
```

- **Użycie**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |
| `#2` | ID wpisu |


### x hub site media

Zarządzaj zasobami obrazów strony. Przesłane obrazy zwracają ścieżkę względną do odwołań w polach images wpisów lub w szablonach.

Dozwolone są tylko jpeg/png/gif/webp (SVG jest zablokowane ze względu na ryzyko XSS).


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | Prześlij obraz do Page i zwróć imageId oraz ścieżkę względną |


### x hub site media upload

Prześlij obraz do Page i zwróć imageId oraz ścieżkę względną


- **Przykłady**:

Prześlij obraz i pobierz ścieżkę względną

```sh
x hub site media upload <siteId> <image>
```

- **Użycie**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID witryny |
| `#2` | Ścieżka lokalnego pliku obrazu (jpeg/png/gif/webp), maks. 5MB |

---
url: /pl/mod/emoji/cookbook-1.md
---

# x emoji - Asystent emoji w wierszu poleceń

Nadal męczysz się z wpisywaniem lub znajdowaniem konkretnych emoji w wierszu poleceń? A może chcesz wiedzieć, do której kategorii należy dane emoji? Polecenie `x emoji` to Twój potężny sprzymierzeniec! Pozwala nie tylko wygodnie przeglądać i wyszukiwać ogromne ilości emoji, ale też łatwo używać ich w skryptach i dokumentach, a nawet utrzymywać lokalną bibliotekę emoji zsynchronizowaną ze standardami Unicode.

Zobaczmy szybko podstawowe możliwości `x emoji` na kilku prostych i praktycznych przykładach!

::: tip Wskazówka
`x emoji` to potężne narzędzie wiersza poleceń, które obsługuje interaktywne przeglądanie, precyzyjne filtrowanie, eksport danych i automatyczne aktualizacje.
:::

## Interaktywne odkrywanie: przenośna encyklopedia emoji

Czasem po prostu chcesz przejrzeć, jakie ciekawe emoji są dostępne, albo znaleźć jedno na podstawie ogólnego wrażenia. W takiej sytuacji najprostszym i najbardziej bezpośrednim sposobem jest uruchomienie interaktywnej aplikacji `x emoji`.

Wystarczy wpisać w terminalu:

::::ul
::: li Uruchom `x emoji`

```sh
x emoji
```

:::
::::

![emoji.1_1](/pl/image/mod/emoji.1_1.webp)

:::: ul
::: li **Nawigacja strzałkami**
Przeglądaj listę za pomocą ↑/↓.
:::
::: li **Panel szczegółów**
Zobrz glif, opis, grupę i powiązane metadane.
:::
::: li **Wyszukiwanie**
Większość selektorów przypisuje `/` do wyszukiwania, dzięki czemu szybko przeskoczysz do szukanej pozycji.
:::
::::

To jak posiadanie stale aktualizowanego i zawsze pod ręką słownika emoji — bardzo intuicyjne i wygodne.

## Precyzyjne wyszukiwanie: filtrowanie według kategorii i podkategorii

Jeśli masz bardziej konkretny cel, na przykład wiesz, że szukane emoji należy do kategorii „smileys” i podkategorii „face-smiling”, polecenie `x emoji ls` pomoże ci je precyzyjnie odnaleźć.

Załóżmy, że chcesz znaleźć wszystkie emoji z kategorii „smileys” (Smileys & Emotion) i podkategorii „face-smiling” (Smiling Faces) — postępuj tak:

::::ul
::: li Wypisz według kategorii i podkategorii

```sh
x emoji ls smileys face-smiling
```

:::
::::

![emoji.1_2](/pl/image/mod/emoji.1_2.webp)

Po wykonaniu terminal wypisze wszystkie emoji spełniające te dwa warunki. Jest to bardzo przydatne, gdy szybko szukasz serii powiązanych emoji, na przykład zestawu konkretnych emoji motywu do artykułu lub komentarza w skrypcie.

::: tip Wskazówka
Wszystkie dostępne opcje kategorii i podkategorii możesz zobaczyć przez `x emoji ls --help`.
:::

## Eksport danych: format CSV do dalszego przetwarzania

`x emoji` pozwala nie tylko oglądać emoji, ale także eksportować wyniki w różnych formatach do dalszego przetwarzania. CSV (Comma-Separated Values) to powszechny format danych tabelarycznych, z łatwością parsowany przez różne arkusze kalkulacyjne i języki skryptowe.

Jeśli chcemy wyeksportować wynik poprzedniego polecenia (znalezienie emoji z kategorii `smileys` i podkategorii `face-smiling`) w formacie CSV, wystarczy dodać parametr `--csv`:

::::ul
::: li Eksportuj jako CSV

```sh
x emoji ls smileys face-smiling --csv
```

:::
::::

![emoji.1_3](/pl/image/mod/emoji.1_3.webp)

Każdy wiersz reprezentuje jedno emoji i zawiera opis, sam znak emoji, podgrupę, główną grupę, punkt kodowy Unicode, status oraz informację o wersji Unicode. Te dane możesz z łatwością zaimportować do arkusza kalkulacyjnego albo przeanalizować i wykorzystać w skryptach.

## Bądź na bieżąco: aktualizuj bibliotekę emoji

Świat emoji też ciągle się zmienia. Standardy Unicode regularnie wydają nowe emoji. Aby polecenie `x emoji` korzystało z najnowszej listy emoji, musisz regularnie aktualizować lokalny pakiet zasobów emoji.

Aktualizacja jest bardzo prosta:

::::ul
::: li Zaktualizuj lokalne dane emoji

```sh
x emoji update
```

:::
::::

Po wykonaniu tego polecenia `x emoji` pobierze najnowszy plik danych emoji z oficjalnych źródeł lub mirrorów (na przykład `unicode.org` albo jego mirrorów). Warto uruchamiać je regularnie, aby mieć dostęp do wszystkich najnowszych i najfajniejszych emoji!

::: warning Uwaga
Regularna aktualizacja biblioteki emoji zapewnia korzystanie z najnowszych emoji, ale pierwsze pobranie może zająć trochę czasu w zależności od prędkości łącza.
:::

---

Te przykłady pozwoliły opanować podstawowe użycie polecenia `x emoji`. Niezależnie od tego, czy chodzi o szybkie przeglądanie, precyzyjne wyszukiwanie, eksport danych, czy aktualizacje, `x emoji` daje użytkownikom CLI potężne i wygodne narzędzie do pracy z emoji. Wypróbuj te polecenia w swoim terminalu i dodaj więcej radości i koloru do pracy w wierszu poleceń!

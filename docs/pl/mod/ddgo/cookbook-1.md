---
url: /pl/mod/ddgo/cookbook-1.md
---

# x ddgo - inteligentne narzędzie do wyszukiwania w DuckDuckGo z wiersza poleceń

DuckDuckGo ceniony jest przez wielu użytkowników za nacisk na prywatność. Polecenie `x ddgo`, jako część ekosystemu `x-cmd`, przenosi możliwości wyszukiwania DuckDuckGo prosto do Twojego terminala, dokładając wygodę i inteligencję AI, dzięki czemu z wiersza poleceń uzyskasz dostęp do informacji z sieci sprawnie i precyzyjnie.

Niezależnie od tego, czy chcesz szybko sprawdzić jakąś informację, przeprowadzić research techniczny, czy poprosić AI o pomoc w filtrowaniu i rozumieniu wyników wyszukiwania, `x ddgo` może stać się Twoim potężnym asystentem.

## Podstawowe wyszukiwanie: błyskawiczne informacje

Najbardziej podstawowe użycie jest proste — wystarczy dodać słowa kluczowe po `x ddgo`.

```sh
x ddgo bash
```

![ddgo.1_1](/pl/image/mod/ddgo.1_1.webp)

Po wykonaniu `x ddgo` łączy się z DuckDuckGo, aby wyszukać. Jeśli Twój terminal jest środowiskiem interaktywnym, domyślnie wyniki są wyświetlane w przejrzystym interaktywnym interfejsie „app", zwykle z tytułami, streszczeniami i linkami. W środowisku nieinteraktywnym (np. przy wyjściu przekierowanym do potoku) domyślnie używany jest format YAML.

![ddgo.1_2](/pl/image/mod/ddgo.1_2.webp)

::: tip
Ten domyślny interfejs interaktywny jest przyjazny użytkownikowi. Możesz wygodnie przeglądać wyniki i wykonywać dalsze działania, takie jak otwieranie linków czy kopiowanie treści do schowka.
:::

## Precyzyjna kontrola liczby wyników: opcja `--top`

Czasem nie potrzebujesz ogromnej liczby wyników — wystarczą najbardziej trafne. `x ddgo` udostępnia opcję `--top`, pozwalającą określić liczbę wyników wyszukiwania.

Na przykład, aby pobrać 10 najlepszych wyników dla „bash":

```sh
x ddgo --top 10 bash
```

![ddgo.1_3](/pl/image/mod/ddgo.1_3.webp)

To pomaga szybciej skupić się na najbardziej prawdopodobnie istotnych informacjach i oszczędza czas na przeglądanie.

## Napędzane przez AI: inteligentne filtrowanie i wnioski (`--ai`)

Mocną stroną `x ddgo` są zintegrowane możliwości AI. Dzięki opcji `--ai` AI może włączyć się w proces przetwarzania wyników wyszukiwania, pomagając ocenić ich trafność i tworzyć streszczenia.

- Gdy użyjesz `x ddgo --ai <your query>`:
    1. `x ddgo` wykonuje najpierw standardowe wyszukiwanie w DuckDuckGo.
    2. Następnie przekazuje uzyskane wyniki do modelu AI (takiego jak Gemini czy OpenAI GPT).
    3. Model AI analizuje każdy wynik, wystawia ocenę trafności (1–5, gdzie 5 to najwyżej) i generuje krótki nagłówek oraz komentarz wyjaśniający uzasadnienie oceny.
    4. Na końcu te wzbogacone przez AI wyniki są przedstawiane w interaktywnej aplikacji tabelarycznej, domyślnie posortowanej według oceny AI, więc od razu widzisz wyniki, które AI uznaje za najbardziej istotne.

Wypróbuj to polecenie, aby doświadczyć różnicy, jaką wnosi AI:

```sh
x ddgo --ai bash
```

![ddgo.1_4](/pl/image/mod/ddgo.1_4.webp)

W tej interaktywnej tabeli wyraźnie widać ocenę AI dla każdego wyniku, wraz z punktacją, wygenerowanym przez AI nagłówkiem i komentarzem, a także oryginalnym tytułem, streszczeniem i linkiem. To bardzo pomaga w szybkim odsiewaniu wartościowej treści z dużej ilości informacji.

## Wyszukiwanie zaawansowane i wyjście sformatowane: `dump` oraz opcje wyjścia

Podpolecenie `dump` modułu `x ddgo` (zwykle jest też zachowaniem domyślnym) stanowi rdzeń wykonywania wyszukiwań i wypisywania wyników. W połączeniu z konkretną składnią wyszukiwania i opcjami formatu wyjścia pozwala zaspokoić bardziej zaawansowane potrzeby.

Na przykład, aby wyszukać treści o `jq` w konkretnej witrynie `x-cmd.com` i otrzymać wyniki w formacie JSON:

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

![ddgo.1_5](/pl/image/mod/ddgo.1_5.webp)

Tutaj `site:x-cmd.com` to standardowa składnia wyszukiwania DuckDuckGo ograniczająca zakres wyszukiwania. Opcja `--json` określa format wyjścia.

Oprócz `--json` polecenie `dump` obsługuje kilka formatów wyjścia na potrzeby różnych scenariuszy:

::::ul
:::li `--yml`
Wyjście w formacie YAML
:::

:::li `--csv`
Wyjście w formacie CSV
:::

:::li `--raw`
Wyjście surowych danych HTML/tekstowych pobranych z DuckDuckGo (po wstępnym sparsowaniu)
:::

:::li `--llm`
Wyjście w formacie odpowiednim do bezpośredniego podania dużemu modelowi językowemu (LLM) do dalszego przetwarzania
:::

:::li `--app` (domyślnie przy wyjściu do TTY)
Wyświetlenie jako interaktywna aplikacja TUI
:::
::::

::: tip
Możesz też użyć opcji `--nocache`, aby zawsze pobierać najnowsze wyniki wyszukiwania z sieci, zamiast korzystać z lokalnej pamięci podręcznej.
:::

## Podsumowanie

`x ddgo` to nie tylko prosty klient DuckDuckGo w wierszu poleceń. Dzięki głębokiej integracji z `x-cmd`, a w szczególności wprowadzeniu możliwości AI, daje użytkownikom potężne, inteligentne i wysoce konfigurowalne doświadczenie wyszukiwania z wiersza poleceń. Niezależnie od codziennych zapytań czy głębokiego wydobywania informacji, `x ddgo` warto wypróbować.

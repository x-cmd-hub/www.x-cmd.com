---
url: /pl/mod/smart/cookbook-1.md
---

# x smart - Twój asystent stanu dysków w terminalu

Stan dysku ma kluczowe znaczenie dla bezpieczeństwa danych i stabilnej pracy systemu. `smartctl` to potężne narzędzie wiersza poleceń do monitorowania i raportowania danych SMART (Self-Monitoring, Analysis, and Reporting Technology) dysków twardych (HDD) i dysków SSD. Używanie `smartctl` bezpośrednio wymaga jednak ręcznej instalacji, zapamiętywania złożonych parametrów poleceń i podawania ścieżek urządzeń, co może być barierą dla osób nieznających systemów Linux/Unix.

`x smart` powstało, aby rozwiązać te problemy. To narzędzie do sprawdzania stanu dysków w terminalu, przeznaczone dla wszystkich użytkowników i zaprojektowane tak, aby zapewnić wygodne i intuicyjne doświadczenie w wierszu poleceń. Dzięki `x smart` nie musisz instalować `smartctl` ani pamiętać ścieżek urządzeń, aby szybko zobaczyć informacje SMART o dyskach.

::: warning
Polecenie smartctl wymaga uruchomienia z uprawnieniami root, aby uzyskać dostęp do danych SMART dysku. Jeśli jesteś użytkownikiem Linuxa, x smart automatycznie wywoła moduł sudo, aby uruchomić polecenia — nie musisz ręcznie dodawać przedrostka sudo
:::

## Szybki start: interaktywny przegląd dysków

Najpopularniejszym i najbardziej intuicyjnym użyciem `x smart` jest bezpośrednie uruchomienie polecenia, które w trybie interaktywnym wypisze lokalne urządzenia dyskowe, dzięki czemu łatwo wybierzesz dysk do sprawdzenia.

```sh
# Równoważne x smart --app
x smart
```

![smart_app](/pl/image/mod/smart.1.webp)

To polecenie wypisuje wszystkie dostępne urządzenia dyskowe i poprosi cię o wybór dysku do sprawdzenia. Po wyborze zostanie wyświetlona szczegółowa informacja SMART o tym dysku.

## Wyświetlanie informacji SMART o wskazanym dysku

Jeśli chcesz poznać szczegółowe informacje o konkretnym dysku, dodaj parametr `-a` i ścieżkę urządzenia po `x smart`:

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/pl/image/mod/smart.2.webp)

To polecenie wypisuje szczegółowe informacje SMART o wskazanym dysku, tak samo jak wyjście po wyborze dysku w trybie interaktywnym. Jest to bardzo przydatne przy automatyzacji skryptów lub szybkim sprawdzaniu konkretnych dysków. Typowe ścieżki urządzeń to `/dev/sda` i `/dev/nvme0n1` w Linuxie oraz `/dev/disk0` w macOS.

## Połączenie z AI dla inteligentnej analizy stanu dysku

Siła `x smart` tkwi nie tylko w pozyskiwaniu surowych danych, ale także w bezproblemowej integracji z modułami AI x-cmd (takimi jak `@gemini`), które potrafią inteligentnie przeanalizować dane o stanie dysku i przedstawić raport.

### Generowanie raportu stanu dysku

Możesz przekierować (`|`) wyjście `x smart` bezpośrednio do modułu "@gemini", a AI wygeneruje dla ciebie profesjonalny raport o stanie dysku.

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/pl/image/mod/smart.3.webp)

To polecenie bierze dane SMART z `/dev/disk0` jako wejście, a `@gemini` analizuje na tej podstawie stan zdrowia dysku, generując zrozumiały raport wskazujący potencjalne problemy i zalecenia.

### Interaktywna rozmowa o stanie dysku

Jeśli chcesz zagłębić się w konkretny wskaźnik dysku lub masz pytania o raport, możesz bezpośrednio porozmawiać z AI.

```sh
x smart -a /dev/disk0 | @gemini
```

Po wykonaniu tego polecenia `@gemini` uruchomi sesję interaktywną z wcześniej wczytanymi danymi SMART dysku. Możesz zadać AI pytania takie jak "Jaki jest stan zdrowia tego dysku?", "Co oznacza atrybut `Reallocated_Sector_Ct`?" czy "Czy powinienem martwić się atrybutem `Current_Pending_Sector`?", a AI odpowie profesjonalnie, opierając się na danych.

## Przeszukiwanie oficjalnej dokumentacji smartmontools.com

Gdy podczas przeglądania danych SMART natkniesz się na nieznane atrybuty lub kody błędów albo chcesz dowiedzieć się więcej o `smartctl`, `x smart` udostępnia wygodną funkcję wyszukiwania w oficjalnej dokumentacji.

```sh
x smart : disk health
```

To polecenie używa DuckDuckGo, aby wyszukać treść "disk health" na stronie `smartmontools.com`, i prezentuje wyniki w interaktywnym formacie tabeli. Możesz swobodnie przeglądać wyniki, aby znaleźć potrzebne materiały oficjalne.

::: tip
x smart można połączyć z modułami AI, aby automatycznie analizować stan zdrowia dysku
:::

## Więcej informacji

Odwiedź naszą stronę główną, aby dowiedzieć się więcej: https://x-cmd.com/mod/smart

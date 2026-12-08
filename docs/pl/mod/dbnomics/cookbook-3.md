---
url: /pl/mod/dbnomics/cookbook-3.md
---

# Bez API Key — jedno polecenie daje Twojemu agentowi ekonomiczną wiedzę

Dodajesz swojemu agentowi możliwość analizy danych gospodarczych. Musi odpowiadać na pytania w rodzaju „Jaki wpływ na waluty rynków wschodzących miałby cięcie stóp Fed o 50 punktów bazowych?"

Potrzebujesz źródła danych gospodarczych. Kilka popularnych opcji:

- **Bloomberg API**: koszt zaczyna się od 20 000 USD rocznie. Dane najbardziej kompletne, ale poza zasięgiem małych zespołów.
- **FRED API**: bezpłatne, ale wymaga wypełnienia formularza i kilkudniowego oczekiwania na zatwierdzenie klucza. Dane w głównej mierze amerykańskie.
- **Własne scrapowanie IMF / BIS / ECB**: każda platforma ma inne formaty. Parsowanie, czyszczenie i wyrównywanie osi czasu — piszesz to wszystko sam.

Żadne z nich nie jest idealne. Za drogie, za wolne albo zbyt dużo kodu klejącego.

## DBnomics

x dbnomics podchodzi do tego inaczej. Sam DBnomics to platforma agregująca otwarte dane — bez paywalli, bez wymogu rejestracji, bez API Key. 96 platform danych i 43 000 zbiorów jest w pełni dostępnych. x dbnomics opakowuje to w CLI, ściskając pracę nad szukaniem danych, pobieraniem ich i wyrównywaniem osi czasu do jednego polecenia.

Dla deweloperów oznacza to trzy rzeczy.

### Brak uwierzytelniania do zarządzania

Żadnych kluczy API do wystąpienia o, żadnych tokenów do odświeżania, żadnych formularzy rejestracji do wypełnienia. Jeśli Twój agent potrafi uruchomić powłokę, potrafi pobrać dane.

### Brak kodu klejącego do pisania

Wyjście przychodzi wprost w CSV lub JSON — nie trzeba parsować zastrzeżonego formatu odpowiedzi każdej platformy. Wiele szeregów o niedopasowanych osiach czasu? `align` wyrównuje je automatycznie i uzupełnia luki wartością null. Nie jest potrzebna żadna własna logika scalania.

### Agenci mogą sami przeglądać dane

Daj agentowi dostęp do `x dbnomics search` i `x dbnomics index ls`, a będzie w stanie sam przeszukiwać zbiory danych, znajdować wskaźniki i pobierać wyniki. Nie musisz z góry wyliczać wszystkich dostępnych wskaźników.

Bloomberg jest za drogi, FRED za wolny, własne scrapowanie za bolesne. x dbnomics wypełnia dokładnie tę lukę — warstwę danych gospodarczych, która nie wymaga klucza.

---

## FAQ

### P: To jest bezpłatne — czy jakość danych jest wiarygodna?

Dane pochodzą z oficjalnych instytucji, takich jak IMF, BIS, ECB i Bank Świata. DBnomics to jedna z największych na świecie platform agregujących otwarte dane gospodarcze, szeroko używana w nauce i finansach. x dbnomics jedynie standaryzuje i cache'uje dane — nie zmienia źródłowych wartości.

### P: Jak często dane są aktualizowane?

To zależy od pierwotnego źródła danych. Wskaźniki miesięczne (CPI, zatrudnienie) są zwykle aktualizowane w ciągu 1–2 dni od publikacji. Wskaźniki roczne aktualizują się w ramach swojego cyklu publikacji. Aktualną aktualizację sprawdzisz poleceniem `x dbnomics lastupdate`.

### P: Czym to się różni od bezpośredniego użycia REST API DBnomics?

x dbnomics dodaje trzy warstwy ponad API:

1. System aliasów — `bls.cpi` zamiast `BLS/cu/CUSR0000SA0`, co ułatwia agentom zrozumienie i zapamiętanie;
2. Polecenie `align` automatycznie wyrównuje osie czasu wielu szeregów, bez potrzeby własnej logiki scalania;
3. Wbudowany cache na 1 godzinę, dzięki czemu identyczne zapytania nie uderzają w zdalne API.

### P: Jak dać Agentowi znać, jakie dane są dostępne?

Proste podejście: umieść wyjście `x dbnomics alias` w promptcie systemowym — agent widzi pełną listę aliasów i wie, co może odpytywać. Zaawansowane podejście: daj agentowi dostęp do `x dbnomics search` i `x dbnomics index ls`, aby mógł przeglądać je na bieżąco.

---
url: /pl/mod/free/cookbook-2.md
---

# Zagląd w model pamięci macOS | filozofia projektu x free

## Dlaczego pamięć w macOS jest tak złożona?

Jeśli używałeś polecenia `free` w Linuksie, a potem zajrzałeś do `vm_stat` w macOS, możesz być zdezorientowany — dlaczego statystyki pamięci w macOS są tak nieuporządkowane? `wired`, `active`, `inactive`, `speculative`, `throttled`, `purgeable`, `occupied`... te pojęcia przytłaczają.

**Sedno problemu: macOS stosuje złożone mechanizmy kompresji pamięci i cache'owania warstwowego.**

Linux stosuje prostą strategię Swap (zapisywanie na dysk), natomiast macOS — aby pogodzić wydajność z żywotnością SSD — wprowadził Memory Compressor, który kompresuje strony pamięci nieaktywnej i trzyma je w pamięci, zamiast zapisywać je bezpośrednio na dysk.

## Kluczowa myśl: model tożsamości x-cmd

**Najpierw zastrzeżenie: to nie jest model z oficjalnej dokumentacji macOS — to oryginalny framework rozumienia pamięci opracowany przez zespół x-cmd.**

Mierząc się ze złożonymi statystykami pamięci macOS, opracowaliśmy **zwięzłą tożsamość**:

```
app + purgeable + cache = active + inactive + spec
```

Głębokie znaczenie tego równania:
- **Warstwa Detail (po lewej)**: rozumienie pamięci według **przeznaczenia** — dane aplikacji, cache możliwe do wyzwolenia, cache plików
- **Warstwa vm_stat (po prawej)**: rozumienie pamięci według **stanu** — strony aktywne, nieaktywne, spekulatywne

**Dlaczego ta tożsamość jest ważna?**

Ustanawia **matematyczne odwzorowanie** między obiema perspektywami. Użytkownik może na warstwie Detail rozumieć, „na co moja pamięć jest zużywana” (aplikacja, cache, pamięć możliwa do wyzwolenia), jednocześnie wiedząc, jakim fizycznym stanom w warstwie vm_stat odpowiadają.

**Wartość tego modelu**:
- **Unika przeciążenia informacją**: upraszcza ponad 10 pól vm_stat do 6 pojęć
- **Zachowuje sedno wglądu**: która pamięć to dane użytkownika, która jest możliwa do wyzwolenia, która zarezerwowana przez system
- **Możliwość sprawdzenia**: mimo 1–2% błędu statystycznego tożsamość zasadniczo obowiązuje, co dowodzi wiarygodności modelu

## Warstwa Detail i warstwa vm_stat: dwa przedstawienia pamięci

Sednem projektu `x free` jest **widok dwuwarstwowy**:

```
Detail layer (conceptual view): wired  compressed  app  purgeable  cache  available
                                      ↓         ↓      ↓        ↓       ↓         ↓
vm_stat layer (raw counters): wired   occupied    -        -       -   spec+throt+free
```

### Warstwa Detail: pojęciowy widok skierowany do użytkownika

Ta warstwa odpowiada na pytanie **„na co jest zużywana pamięć”**:

| Pole | Znaczenie | Metafora w interfejsie |
|-------|---------|-------------|
| **wired** | Pamięć zarezerwowana przez jądro (Pages wired down) | 🔴 **Czerwony** — w pełni zablokowana, nie można jej odzyskać |
| **compressed** | Dane skompresowane | 🔴 **Czerwony** — zajęta, choć skompresowana nadal zablokowana |
| **app** | Zbiór roboczy aplikacji | 🔴 **Czerwony** — aktywnie używana pamięć aplikacji |
| **purgeable** | Cache możliwy do wyzwolenia | 🟢 **Zielony** + **Podkreślenie** — oznaczenie pamięci odzyskiwalnej |
| **cache** | Cache plików | 🟢 **Zielony** + **Podkreślenie** — oznaczenie pamięci odzyskiwalnej |
| **available** | Dostępna natychmiast | 🟢 **Zielony** — naprawdę „wolna” |

**Znaczenie kodowania kolorami:**
- 🔴 **Czerwony = obecnie zajęta**: pamięć aktualnie używana przez system lub aplikacje
- 🟢 **Zielony = wolna lub prawdopodobnie odzyskiwalna**: `purgeable`, `cache`, `available` oraz `free/spec/throt` z warstwy vm_stat
- **Podkreślenie = relacja sumy**: `purgeable + cache + app = active + inactive`

**Uwaga o kolorze app:**
Teoretycznie część pamięci aplikacji (nieaktywna) może zostać skompresowana albo przeniesiona na dysk, nie da się jednak trafnie odróżnić aktywnej i nieaktywnej pamięci aplikacji (błędy szacowania mogą powodować rozbieżność z sumą). Dla ostrożnego szacowania `app` jest oznaczane na czerwono i **nie jest wliczane do `reusable`**. Tylko jednoznacznie odzyskiwalne `purgeable` i `cache` są wliczane jako pamięć odzyskiwalna.

### Warstwa vm_stat: widok surowych liczników

Ta warstwa pokazuje **surowe liczniki z polecenia vm_stat**:

| Pole | Odpowiadające strony | Opis |
|-------|---------------------|-------------|
| **wired** | Pages wired down | tak samo jak w warstwie Detail |
| **compressed** | Pages occupied by compressor | strony fizyczne zajęte przez kompresor |
| **active** | Pages active | ostatnio aktywne strony anonimowe |
| **inactive** | Pages inactive | strony nieaktywne, ale nieskompresowane |
| **free** | Pages free | całkowicie wolne |
| **spec** | Pages speculative | strony zarezerwowane z góry |
| **throt** | Pages throttled | strony throttlowane (limity aplikacji w tle) |

### Referencja pól warstwy Detail

| Pole | Obliczenie | Szczegółowy opis |
|-------|-------------|----------------------|
| **hardware** | `hw.memsize - hw.memsize_usable` | **Pamięć zarezerwowana przez sprzęt**. Trwale zajęta przez firmware, GPU, EFI itd. System operacyjny nie może nią zarządzać ani jej używać. Na Macach 128GiB zazwyczaj rezerwuje się około ~1,8–1,9 GiB |
| **wired** | `Pages wired down` | **Pamięć zarezerwowana przez jądro**. Obejmuje kod jądra, sterowniki, krytyczne struktury i pamięć zablokowaną przez `mlock()`. **Nie można jej przenosić na dysk ani kompresować**. Pod presją pamięci to jedyna część całkowicie nieodzyskiwalna |
| **compressed** | `Pages occupied by compressor` | **Rozmiar danych skompresowanych**. Strony fizyczne zajęte przez kompresor pamięci. Nadal zajęte mimo kompresji, nie można ich wykorzystać do innych celów |
| **app** | `Anonymous pages - Pages purgeable` | **Zbiór roboczy aplikacji**. Pamięć anonimowa faktycznie używana przez aplikacje (bez purgeable). Oznaczana na czerwono, ponieważ nie da się trafnie wyodrębnić części odzyskiwalnej |
| **purgeable** | `Pages purgeable` | **Cache możliwy do wyzwolenia**. Pamięć oznaczona przez aplikację, którą można wyczyścić lub przenieść na dysk pod presją. Wliczana do pamięci odzyskiwalnej |
| **cache** | `File-backed pages` | **Cache plików**. Strony pamięci zmapowane z plików, można je odzyskać. Wliczana do pamięci odzyskiwalnej |
| **available** | `Pages free + Pages throttled` | **Dostępna natychmiast**. Naprawdę wolna pamięć (z wyjątkiem spekulatywnej). Pamięć, którą system może natychmiast przydzielić na nowe żądania |

**Dlaczego `purgeable/cache` z warstwy Detail nie mają bezpośrednich odpowiedników w warstwie vm_stat?**

Bo są rozproszone w `active/inactive` — pamięć purgeable w macOS jest **oznaczeniem**, a nie niezależnym typem strony. `vm_stat` widzi fizyczne stany stron, natomiast `purgeable` jest atrybutem logicznym.

## Tożsamości: matematyczne wyrażenie spójności danych

```
total ≈ wired + compressed + app + purgeable + cache + available
available = free + spec + throt
app + purgeable + cache = active + inactive  (suma warstwy Detail = suma warstwy vm_stat)
```

Ostatnia linia to głębokie znaczenie podkreśleń w `x free`: **ustanowienie odwzorowania między warstwą Detail a warstwą vm_stat za pomocą wizualnego wyrównania i tożsamości matematycznej**.

## Filozofia projektu: dlaczego te pojęcia?

### 1. Pozycjonowanie: warstwa środkowa

`x free` jest pozycjonowane jako: **bardziej zawodowe niż GUI (Menedżer zadań), prostsze niż vm_stat**.

| Narzędzie | Charakterystyka | Problem |
|------|-----------------|---------|
| Menedżer zadań | Zbyt uproszczone (tylko App/Wired/Compressed/Used) | Za mało informacji, nie da się zrozumieć przydziału pamięci |
| vm_stat | Zbyt niskopoziomowe (surowe liczby stron) | Trudne do zrozumienia, abstrakcyjne pojęcia |
| **x free** | Punkt pośredni — zawodowy, a zarazem zrozumiały | ✅ Równowaga między profesjonalizmem a czytelnością |

### 2. Nazewnictwo oparte na vm_stat

Zasada nazewnictwa: **wprost używamy terminologii vm_stat i nie wprowadzamy zbędnych nowych pojęć**.

| Pole x free | Źródło | Dlaczego nie tworzymy nowych terminów? |
|--------------|--------|---------------------------|
| `wired` | `Pages wired down` | Wprost, użytkownik może odszukać w vm_stat |
| `compressed` | `Pages occupied by compressor` | Wprost, jasne i jednoznaczne |
| `free` | `Pages free` | Wprost, spójne z systemem |
| `spec` | `Pages speculative` | Skrót, ale rozpoznawalny |

**Celowo pominięte pojęcia**:
- bez koncepcji Linuksa `buff/cache` i `shared` (unikamy pomieszania między platformami)
- bez nowego systemu terminologii oderwanego od vm_stat (zachowujemy porównywalność)

### 3. Warstwa Detail wprowadza tylko kilka intuicyjnych pojęć

W oparciu o vm_stat wprowadzamy tylko 3 nowe pojęcia:

| Nowe pojęcie | Znaczenie | Powód wprowadzenia |
|-------------|---------|-------------------------|
| **reusable** | Pamięć odzyskiwalna (purgeable + cache + available) | Unika pomieszania z `free` z vm_stat i `available` z warstwy Detail |
| **app** | Zbiór roboczy aplikacji (Anonymous - purgeable) | Bardziej intuicyjne niż `anonymous`, unika koncepcji `anon` z Linuksa |
| **cache** | Cache plików (File-backed pages) | Intuicyjne, podobne do Linuksa, choć inna implementacja |

**Dlaczego nie wprowadzamy więcej pojęć?**
- Każde nowe pojęcie zwiększa obciążenie poznawcze
- Celem znalezienie równowagi między „pełnym zrozumieniem” a „łatwym zrozumieniem”

### 4. Wartość tożsamości (przybliżonych równości)

**Pytanie**: dlaczego dopuszczamy rozbieżność 1–2% zamiast dokładnej równości?

**Odpowiedź**:
1. **Rzeczywistość fizyczna**: vm_stat nie jest atomowym migawką, liczniki są zbierane w różnych momentach
2. **Dynamika jądra**: jądro może przydzielać lub odzyskiwać pamięć w trakcie zbierania danych
3. **Wartość modelu**: mimo przybliżenia tożsamości pomagają użytkownikom zbudować **kompletny model pojęciowy pamięci**

```
app + purgeable + cache ≈ active + inactive + spec
```

To przybliżone równanie wyróżnione **wizualnymi podkreśleniami** pomaga użytkownikom zrozumieć: **ta sama pamięć fizyczna, różne przedstawienia na różnych warstwach abstrakcji**.

**Kompromisy projektowe**:
- precyzja a zrozumiałość: wybieramy tę drugą
- kompletność a prostota: osiągamy obie dzięki warstwowaniu (Mem/Detail/vm_stat)

### Podsumowanie zasad projektu

```
┌─────────────────────────────────────────────────────────┐
│  Zasady projektu x free                                 │
├─────────────────────────────────────────────────────────┤
│  1. Warstwa środkowa: zawodowo < x free < surowy poziom │
│  2. Kotwica nazw: terminologia vm_stat wprost           │
│  3. Ograniczone pojęcia: tylko 3 nowe                   │
│  4. Przybliżenie ma wartość: model > precyzja           │
│  5. Metafora wizualna: kolor + podkreślenie             │
└─────────────────────────────────────────────────────────┘
```

### Ewolucja projektu: od niepowodzenia tożsamości do kolumny hardware

**To nie jest błąd — to historia podróży projektowej.**

W wczesnych wersjach `x free` opieraliśmy się na jednej tożsamości, aby weryfikować poprawność danych:
```
app + purgeable + cache = active + inactive
```

Na **Macu 32GiB** to równanie wydawało się „zasadniczo obowiązywać” — rozbieżność wynosiła zaledwie kilkaset MiB, czyli mieściła się w akceptowalnym zakresie. Przyczynialiśmy to różnicom czasowym lub dynamicznemu przydzielaniu pamięci przez jądro.

Kiedy jednak wdrożyliśmy kod na **Macu 128GiB**, problem stał się nie do podważenia:
- liczniki `vm_stat` sumowały się jedynie do **~126GiB**
- **brakowało całych 1,9GiB** (a nie zaledwie kilkuset MiB!)
- gdyby to był błąd statystyczny, współczynnik wynosiłby **1,5%** — całkiem niedopuszczalne

**Dociekanie prawdy**:
1. **Podejrzenie błędu obliczeń**: sprawdziliśmy skrypty AWK i potwierdziliśmy brak przepełnienia ani problemów z zaokrąglaniem
2. **Podejrzenie pominięcia w vm_stat**: porównaliśmy `vm_stat` z `sysctl hw.memsize` i potwierdziliśmy, że ta ostatnia wartość rzeczywiście wynosi 128GiB
3. **Kluczowe odkrycie**: `sysctl hw.memsize_usable` zwracał **126,1GiB**
4. **Prawda wyszła na jaw**: `hw.memsize - hw.memsize_usable = 1,9GiB` — dokładnie brakująca wartość

**Czym jest pamięć zarezerwowana przez sprzęt?**
```
hw.memsize          : 128.0 GiB  (Całkowita pamięć sprzętowa)
hw.memsize_usable   : 126.1 GiB  (Pamięć użyteczna dla systemu)
hardware reserved   :   1.9 GiB  (Użycie firmware/GPU/EFI)
```

**Dokąd zniknęła ta pamięć?**
- **Kod firmware**: zastrzeżone obszary wczytane przy starcie przez firmware EFI/UEFI
- **Mapowanie pamięci GPU**: zastrzeżone mapowanie pamięci dla zintegrowanych lub dedykowanych GPU
- **Zarządzanie systemem**: Secure Enclave i inne obszary bezpieczeństwa w Apple Silicon
- **Nakład na wyrównanie**: koszty wyrównania przy zarządzaniu pamięcią o dużych stronach

**Dlaczego na maszynach 32GiB nie było to oczywiste?**
- maszyny 32GiB rezerwują około **0,8GiB** (2,5%)
- maszyny 128GiB rezerwują około **1,9GiB** (1,5%)
- podobne wartości procentowe, ale ogromnie różne wartości bezwzględne (0,8 vs 1,9)
- na 32GiB łatwo było uznać 0,8GiB za „narzut jądra”

**Decyzja projektowa: dodanie kolumny hardware**

To odkrycie skłoniło nas do dodania kolumny `hardware` do interfejsu:
- **Kolor**: przygaszona czerwień — oznacza „zajęte na stałe, system operacyjny nie może zarządzać”
- **Pozycja**: skrajnie lewa kolumna — oznacza „odliczone od sumy w pierwszej kolejności”
- **Cel**: wyjaśnia, dlaczego `vm_stat` nie widzi całej pamięci

To jest filozofia projektu `x free`: **nie ukrywać złożoności, lecz jasno ją prezentować.**

## wired: specjalna pamięć jądra

**Specjalny charakter pamięci wired**:

| Typ | Można przenieść na dysk | Można skompresować | Opis |
|------|----------|----------------|-------------|
| **wired** | ❌ **NIE** | ❌ **NIE** | **Zablokowana przez jądro, całkowicie nieodzyskiwalna** |
| compressed | ❌ NIE | ✅ Już skompresowana | Już skompresowana w pamięci |
| app | ⚠️ Częściowo | ✅ Częściowo | część nieaktywna jest odzyskiwalna, ale nie da się jej trafnie wyodrębnić |
| purgeable | ✅ Tak | ✅ Tak | można wyczyścić w każdej chwili |
| cache | ✅ Tak | ✅ Tak | cache plików |
| available | Nie dotyczy | Nie dotyczy | już wolna |

**Uwaga o kolorze**: czerwony oznacza jedynie „obecnie zajęta”, a nie całkowicie nieodzyskiwalną. Jednak `wired` jest rzeczywiście jedynym typem całkowicie nieodzyskiwalnym, natomiast `app` jest oznaczane na czerwono i nie wliczane do `reusable` z powodu niemożności trafnego oszacowania części odzyskiwalnej.

## Filozofia projektu interfejsu

Projekt interfejsu `x free` opiera się na zasadzie **„warstwowania poznawczego”**:

1. **Pierwszy wiersz Mem/Swap**: najwyższy poziom przeglądu, odpowiada na pytanie „czy pamięci wystarcza”
2. **Warstwa Detail**: abstrakcja pojęciowa, odpowiada na pytanie „na co jest zużywana pamięć”
3. **Warstwa vm_stat**: surowe szczegóły, odpowiada na pytanie „jak dokładnie jest to liczone na niskim poziomie”

**Znaczenie wcięć i pustych wierszy:**
- wcięcie o 2 kolumny: odsuwa treść od początku wiersza, tworząc wizualnie jednolity blok do czytania
- pusty wiersz: w trybie powtórzeń `-c` zapewnia odpowiednie odstępy między kolejnymi wyjściami

**Podkreślenie zamiast odwróconych kolorów:**
- odwrócone kolory są zbyt gwałtowne i przyciągają uwagę
- podkreślenie delikatnie sugeruje „to jest grupa powiązana relacjami matematycznymi”

## Od vm_stat do Detail: rekodowanie informacji

Surowe wyjście `vm_stat`:
```
Pages wired down: 823142
Pages occupied by compressor: 456789
Pages active: 1234567
Pages inactive: 987654
Pages speculative: 12345
Pages throttled: 0
Pages free: 567890
```

Po rekodowaniu przez `x free`:
```
wired  compressed  app       purgeable  cache   available
3.2 Gi  10.4 Gi     10.7 Gi   341 Mi     5.5 Gi  837.5 Mi
```

**Wartość rekodowania:**
- z „liczb stron” na „jednostki zrozumiałe dla człowieka”
- z „surowych stanów” na „pojęciowe przeznaczenia”
- z „izolowanych liczb” na „systemy zakodowane kolorami”

To jest filozofia projektu `x free`: **uczynić złożony model pamięci macOS zrozumiałym, możliwym do wyciągania wniosków i użytecznym w działaniu.**

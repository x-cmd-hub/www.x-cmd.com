---
url: /pl/mod/termux/cookbook-3.md
---

# Wydajne korzystanie z Termux API

[Termux:API](https://github.com/termux/termux-api) udostępnia interfejs, dzięki któremu Termux może korzystać z funkcji systemu Androida. Umożliwia to sterowanie niektórymi możliwościami sprzętu urządzenia z poziomu wiersza poleceń, takimi jak informacje o baterii, wibracje, SMS czy synteza mowy (TTS). Natywne polecenia są jednak dość rozproszone, co stanowi barierę wejścia dla użytkowników.

`x-cmd` opakowuje te możliwości, jednocząc je w zestawie poleceń `m`. Dzięki temu powiązane operacje łatwiej wywoływać i zapamiętywać, co wyraźnie poprawia wygodę, szczególnie dla nowych użytkowników.

## Przypadki użycia

### 📊 `m info`: pobieranie informacji o środowisku Termux

To polecenie wyświetla kompleksowe informacje, w tym wersję Androida, architekturę CPU, uprawnienia aplikacji oraz wersje pakietów, dając szybki ogólny obraz. Idealnie nadaje się do diagnozowania, debugowania i zbierania informacji zwrotnych.
```bash
m info
```
![info](/pl/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: sprawienie, by terminal przemówił

To polecenie wywołuje systemowy silnik mowy, aby odczytać wskazaną treść (wymaga obsługi TTS przez urządzenie).
```bash
m say "Hello, Termux user"
```
> Świetnie nadaje się na głosowe przypomnienia, asystentów głosowych, a nawet "gadające" skrypty automatyzujące. Wystarczy, że system obsługuje mowę (większość urządzeń z Androidem ma ją wbudowaną), a zadziała!

### 💬 `m sms`: sterowanie SMS-ami z terminala

Bez potrzeby instalowania aplikacji firm trzecich możesz bezpośrednio odczytywać i wysyłać wiadomości SMS z wiersza poleceń:

```bash
m sms ls                    # Odczytaj ostatnie wiadomości SMS
m sms send -n <phone> "Hello"   # Wyślij wiadomość SMS
```

Domyślnie odczytuje 100 najnowszych wiadomości SMS, prezentując je w czytelnej strukturze i uporządkowanym wyjściu. Sprawdza się w scenariuszach takich jak automatyczne kopie zapasowe, monitorowanie treści czy testy automatyzacji.
![sms](/pl/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: zarządzanie stanem baterii

Podgląd bieżącego stanu baterii: `x-cmd` wyświetla w ustrukturyzowanym formacie aktualny poziom naładowania, stan ładowania, kondycję, napięcie i inne informacje.

```bash
m battery
```

Ma zastosowanie w zdalnym monitorowaniu, wykrywaniu niskiego poziomu baterii i w scenariuszach uruchamianych przez skrypty. Na przykład możesz napisać skrypt, który wysyła powiadomienie lub automatycznie wykonuje polecenie, gdy poziom baterii spadnie poniżej 15%.
![battery](/pl/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: otwieranie stron internetowych i plików z terminala

Aby otworzyć pliki lokalne lub odnośniki internetowe:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

Aby skupić się na przeglądaniu stron:
```bash
m br baidu.com
```

### 📳 `m vibrate`: sterowanie wibracjami telefonu

To polecenie powoduje wibrację telefonu przez wskazany czas (w milisekundach), domyślnie 200 ms.
```bash
m vibrate              # Domyślnie wibruje przez 200 ms
m vibrate 1000         # Wibruje przez 1 sekundę
m vibrate -f 3000      # Wymusza wibrację przez 3 sekundy (nawet przy wyciszeniu)
```

## Jak zainstalować Termux:API

Optymalny proces instalacji:

1. **Najpierw zainstaluj aplikację Termux:API.** (Oficjalna rekomendacja Termuxa to pobranie jej ze sklepu F-Droid lub przez [wydania wtyczki Termux:API](https://github.com/termux/termux-api/releases)).
2. **Następnie zainstaluj główną aplikację Termux.** (Oficjalna rekomendacja Termuxa to pobranie jej ze sklepu F-Droid lub przez [wydania głównej aplikacji Termux](https://github.com/termux/termux-app/releases)).
3. Uruchom **Termux:API**, a następnie **Termux App**, w tej konkretnej kolejności.
4. W terminalu Termux zainstaluj `termux-api` za pomocą `termux pkg`:
```bash
pkg update
pkg install termux-api
```

**Ważne uwagi:**
1. **Zarządzanie uprawnieniami**
   Aplikacja Termux poprosi o potrzebne uprawnienia zgodnie ze swoimi funkcjami. Przyznaj je w miarę potrzeb.
2. **Wymagania dotyczące pracy w tle**
   - Zarówno **Termux:API**, jak i główna aplikacja **Termux** muszą działać w tle jednocześnie.
   - **Wyjaśnienie mechanizmu działania**:
     - Główna aplikacja Termux (klient) komunikuje się z Termux:API (serwerem) za pomocą zestawu narzędzi `termux-api`.
     - Termux:API pełni rolę serwera, zapewniając obsługę funkcji na poziomie systemu.
   - **Kluczowe wymaganie**: korzystając z funkcji `termux-api`, koniecznie dopilnuj, aby aplikacja Termux:API pozostała aktywna.
> 📌 **Wskazówka**: niektóre systemy Android mogą ograniczać usługi działające w tle.

## Podsumowanie: wydajniejsze wywoływanie funkcji Termuxa i Androida

Termux ma wbudowane interfejsy dostępu do możliwości systemu Androida, ich użycie może być jednak dość rozproszone. Dzięki opakowaniu poleceń w `m`, które dostarcza x-cmd, użytkownicy mogą szybko wywoływać takie funkcje jak mowa, SMS, stan baterii czy wibracje, bez zapamiętywania złożonych poleceń.

To narzędzie świetnie sprawdzi się u deweloperów i użytkowników terminala, którzy chcą wykorzystać Termux do skryptów automatyzujących, monitorowania systemu, powiadamień o danych i podobnych zadań, znacząco poprawiając praktyczną użyteczność i sprawność operacyjną.

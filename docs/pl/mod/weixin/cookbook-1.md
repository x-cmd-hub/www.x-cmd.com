---
url: /pl/mod/weixin/cookbook-1.md
---

# x weixin - Integracja z WeChat ClawBot

Dla deweloperów najbardziej wyczerpujące wolę chwile to nie naprawianie błędów — tylko czekanie.

Czekanie, aż Agent skończy zadanie, aż migracja bazy danych o wielu gigabajtach się dokończy, aż boleśnie wolne budowanie się spakuje. Ciągłe sprawdzanie w obawie, że proces w międzyczasie wysypie się błędem.
Jeśli prowadzisz jednocześnie kilka eksperymentów, najgorsze jest przeskakiwanie między kilkudziesięcioma kartami, żeby sprawdzić postęp.

`x weixin` jest przeznaczony dla agentów i zautomatyzowanych przepływów pracy. Gdy Twoi agenci lub zautomatyzowane operacje zakończą zadanie, wyślij raport z wykonania, wygenerowane wykresy, a nawet zrzuty ekranu błędów prosto na WeChat.

![x weixin send](/pl/image/mod/weixin_send.1.webp)

## Typowe scenariusze

Gdy Twoi agenci Claude Code, Codex lub inni skończą zadania, wyślij sobie powiadomienie na WeChat — koniec ze wpatrywaniem się w ekran.

```bash
# Powiadom przy udanym wykonaniu zadania
x weixin send --text "✅ Zadanie zakończone"
```

Zintegruj z potokami CI/CD, aby otrzymywać powiadomienia o wdrożeniu kodu i wynikach testów w czasie rzeczywistym — sprawniejsza współpraca w zespole.

```bash
# Powiadom przy udanym wdrożeniu
x weixin send --text "🚀 Projekt wdrożony pomyślnie, wersja: v1.2.3"
```

## Wstępna konfiguracja

Przed użyciem `x weixin` musisz autoryzować konto bota.
Uruchom poniższe polecenie i zeskanuj kod QR w WeChat.

```sh
x weixin login
```

Po udanym zalogowaniu dane uwierzytelniające są automatycznie zapisywane lokalnie — nie musisz logować się ponownie przy kolejnych użyciach.

![x weixin login](/pl/image/mod/weixin_login.webp)

## Wysyłanie wiadomości multimedialnych

Poza tekstem `x weixin` obsługuje wysyłanie obrazów, plików i filmów.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## Nasłuch wiadomości: włącz zautomatyzowane interakcje

`x weixin` realizuje także nasłuch wiadomości. Dzięki długiemu odpytywaniu odbierasz wiadomości wysłane do bota w czasie rzeczywistym, co umożliwia różnego rodzaju zautomatyzowane interakcje.

```sh
x weixin listen poll
```

Gdy uruchomisz nasłuch wiadomości, bot stale monitoruje przychodzące wiadomości. Na podstawie ich treści możesz napisać skrypty realizujące automatyczne odpowiedzi, wyzwalające inne operacje i nie tylko.

![x weixin send](/pl/image/mod/weixin_send.2.webp)

## Poznaj więcej

`x weixin` oferuje dodatkowe przydatne funkcje:

::::ul
:::li Zarządzanie konfiguracją (`--cfg`)
Zarządzaj konfiguracją bota, w tym tokeny, parametrami domyślnymi i nie tylko
:::

:::li Zarządzanie profilami (`--cur`)
Twórz osobne profile konfiguracji dla różnych zastosowań
:::

:::li Szybka wysyłka (`send`)
`x weixin send` to skrót od `x weixin bot send`
:::
::::

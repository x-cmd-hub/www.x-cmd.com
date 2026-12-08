---
url: /pl/start/termux-ish.md
---

# Instalowanie x-cmd w Termux i iSH

🎯 Ten dokument opisuje, jak zainstalować `x-cmd` w środowiskach Termux (Android) i iSH (iOS).

:::warning
Obsługa Termux (Android) i iSH (iOS) przez `x-cmd` jest wciąż w trakcie opracowywania.
:::

## Cele

Powody, dla których podjęliśmy tę pracę:

1. To wyzwanie
2. Niektórzy użytkownicy już próbowali i zgłaszali uwagi w powiązanych zgłoszeniach
3. Te środowiska mają bardziej widoczne problemy z wydajnością, co ułatwia ocenę i skuteczniejsze jej poprawianie

Podobnie jak w systemach BSD, większość funkcji i programów TUI napisanych w Shell i AWK działa normalnie. Problemy koncentrują się głównie na zgodności niektórych pakietów binarnych.

## iOS iSH

iSH to środowisko shella Linux działające na iOS, dostępne do pobrania w App Store.

Obecny stan:
- Instalacja `pkg` ma problemy
- Problemy z wydajnością są wyraźne (nawet na iPhone 14 Pro)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

Termux to środowisko shella Linux działające na Androidzie, dostępne do pobrania w Google Play Store.

Zagłosuj, jak pilne jest dostosowanie do Termux: [Więcej wsparcia dla Termux ?](https://github.com/x-cmd/x-cmd/discussions/218)

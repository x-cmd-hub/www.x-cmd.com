---
url: /pl/mod/dbnomics/cookbook-6.md
---

# Codex — odpytywanie stóp procentowych banków centralnych na świecie

„Czy bank centralny Chin ostatnio obniżył stopy?" — odpowiedź na to pytanie wymaga pobrania historycznych danych o stopach banków centralnych, żeby sprawdzić, czy ostatnio była jakaś obniżka. Dawniej trzeba było wejść na stronę banku centralnego i przeglądać komunikaty albo ręcznie sprawdzać dane na stronie BIS.

Po prostu powiedz Codex, a `x dbnomics` da Ci odpowiedź wprost.

## Szybki start

```bash
Użyj x dbnomics, aby sprawdzić, czy bank centralny Chin ostatnio obniżył stopy — muszę zrozumieć najnowsze trendy polityki monetarnej
```

Codex pobiera historyczne dane o stopach banku centralnego Chin przez alias `bis.rate.cn` i analizuje, czy ostatnio miały miejsce zmiany. Jeśli była niedawna obniżka, Codex zaznacza czas i skalę każdej obniżki; jeśli stopy się nie zmieniały, mówi „bez zmian od X miesięcy".

## FAQ

### P: Jak używać aliasów stóp banków centralnych BIS?

Format to `bis.rate.<country code>`:

- `bis.rate.us` — stopa polityczna Fed
- `bis.rate.cn` — stopa polityczna PBOC
- `bis.rate.eu` — stopa polityczna EBC
- `bis.rate.jp` — stopa polityczna BOJ
- `bis.rate.gb` — stopa polityczna Banku Anglii

Wszystkie kody banków centralnych znajdziesz poleceniem: `x dbnomics code cbpol`

### P: Jakie konkretne informacje podaje Codex?

Dla pytania „Czy bank centralny obniżył stopy?" Codex podaje:
- **Wykres trendu stóp** — szereg czasowy stóp banku centralnego z ostatnich 1–2 lat
- **Ostatnia zmiana** — czas i skalę (na przykład „obniżka stóp o 10 punktów bazowych we wrześniu 2024")
- **Bieżący poziom stóp** — najnowszą wartość
- **Ocena trendu** — na przykład „bez zmian od pół roku"

### P: Czy mogę porównać z innymi bankami centralnymi?

Tak:
- „Użyj x dbnomics, aby sprawdzić, czy Fed podniosł stopy"
- „Użyj x dbnomics, aby porównać trendy stóp w USA i Chin w ciągu ostatnich trzech lat"
- „Użyj x dbnomics, aby zobaczyć, kiedy bank centralny Japonii zakończył ujemne stopy procentowe"

Do porównania stóp wielu krajów użyj polecenia `align`:
```bash
x dbnomics align bis.rate.us bis.rate.cn bis.rate.eu
```

### P: Jakie inne dane udostępnia BIS?

BIS udostępnia również dane o kursach walut w formacie `bis.<currency code>`:
- `bis.eur` — kurs EUR/USD
- `bis.cny` — kurs CNY/USD
- `bis.jpy` — kurs JPY/USD

### P: Jak często aktualizowane są dane o stopach?

Po każdym posiedzeniu banku centralnego w sprawie polityki monetarnej. Fed ma 8 posiedzeń FOMC rocznie (mniej więcej co 6–8 tygodni), EBC około 8–10, a Ludowy Bank Chin około 10–12.

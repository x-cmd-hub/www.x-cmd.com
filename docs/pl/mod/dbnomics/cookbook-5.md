---
url: /pl/mod/dbnomics/cookbook-5.md
---

# Codex — śledzenie najnowszych publikacji danych gospodarczych

Dane gospodarcze mają stały rytm — BLS publikuje CPI na początku każdego miesiąca, IMF publikuje WEO dwa razy w roku, a banki centralne aktualizują stopy procentowe po każdym posiedzeniu zarządu polityki monetarnej. Ale różne instytucje mają różne harmonogramy i nie da się ich wszystkich zapamiętać.

Niech Codex śledzi to za Ciebie za pomocą `x dbnomics`.

## Szybki start

```bash
Użyj x dbnomics, aby sprawdzić, jakie ważne dane gospodarcze zostały ostatnio opublikowane — muszę śledzić najnowsze zmiany makroekonomiczne
```

Codex zwraca listę ostatnio zaktualizowanych zbiorów danych wraz z nazwą źródła, czasem publikacji i zakresem objętych danych. Jeśli właśnie opublikowano ważne dane o PKB, CPI albo stopach procentowych, Codex pobiera je bezpośrednio i podaje kluczowe liczby, na przykład „wzrost PKB USA w III kwartale 2024 wyniósł 2,8%".

## FAQ

### P: Jak używać polecenia lastupdate?

```bash
x dbnomics lastupdate
```

Zwraca listę ostatnio zaktualizowanych zbiorów danych wraz z nazwą źródła (dostawcy), czasem publikacji i zakresem objętych danych.

### P: Jakie źródła danych śledzi Codex?

Domyślnie śledzi najważniejsze:
- **IMF WEO** — zwykle publikowane w kwietniu i październiku
- **BLS** — dane o zatrudnieniu i inflacji w USA, publikowane w pierwszy piątek każdego miesiąca
- **FED** — decyzje o stopach procentowych, publikowane po każdym posiedzeniu FOMC
- **Bank Świata** — ceny surowców, aktualizowane co tydzień
- **BIS** — stopy banków centralnych na świecie, aktualizowane po każdym posiedzeniu banku centralnego

Możesz też poprosić Codex o śledzenie konkretnego źródła, na przykład „śledź tylko aktualizacje IMF przez x dbnomics".

### P: Jak dostać powiadomienie o nowych danych?

Powiedz Codex konkretne reguły:
- „Użyj x dbnomics, aby śledzić dane CPI z BLS i powiadamiaj mnie po każdej publikacji"
- „Powiadom mnie natychmiast, gdy IMF opublikuje WEO"
- „Gdy ogłoszone zostaną wyniki posiedzenia Rezerwy Federalnej, użyj x dbnomics, aby przeanalizować zmiany stóp procentowych"

### P: Czy aktualizacje danych mają opóźnienie?

Platforma DBnomics synchronizuje aktualizacje w ciągu kilku godzin od publikacji danych źródłowych. Jeśli odpytasz natychmiast, możesz zobaczyć komunikat „dane nie zostały jeszcze zaktualizowane" — spróbuj później.

### P: Czy mogę śledzić tylko wybrane kraje?

Tak. Powiedz Codex „śledź przez x dbnomics tylko publikacje danych dla Chin i USA", a odfiltrowuje aktualizacje innych krajów.

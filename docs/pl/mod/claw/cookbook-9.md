---
url: /pl/mod/claw/cookbook-9.md
---

# Codzienne pobieranie wiadomości finansowych, AI daje porady inwestycyjne na podstawie Twoich pozycji

Dla zawodowych inwestorów informacja jest pieniędzmi. Codziennie mierzą się z ogromną ilością wiadomości finansowych, dyskusji w mediach społecznościowych i raportów analitycznych — jak sprawnie odsiać naprawdę wartościowe informacje, zamiast utonąć w szumie?

## Mój problem

Ręczne przeglądanie serwisów finansowych, Weibo, Xueqiu i publicznych profili na WeChat zabiera mnóstwo czasu i energii przy niskiej efektywności. Co ważniejsze, **informacja oderwana od Twoich pozycji jest bezwartościowa**. Ten sam korzystny czynnik polityczny dla mnie, mocno zainwestowanego w nową energię, ma zupełnie inną wartość niż dla pustego portfela.

Chciałem asystenta, który potrafi:

- Na bieżąco przechwytywać najnowsze wiadomości finansowe z obserwowanych mediów
- Łączyć je z moimi pozycjami giełdowymi i nawykami inwestycyjnymi
- Automatycznie analizować sentyment i analitykę techniczną
- Generować rekomendacje inwestycyjne i wysyłać je do mojego arkusza w Feishu

## Moje rozwiązanie

Dzięki integracji platform IM w x claw oraz możliwościom wykonywania zadań przez Agenta AI zbudowałem **zautomatyzowanego asystenta badań inwestycyjnych**.

::::ul
:::li Zbieranie danych
Za pomocą zadań cron automatycznie przechwytuję najgorętsze tematy finansowe z X, Reddit i Xueqiu przed każdym otwarciem rynku

:::li Analiza AI
AI filtruje wiadomości dotyczące moich pozycji (nowa energia, półprzewodniki, konsumpcja), odsiewając nieistotny szum

:::li Generowanie rekomendacji inwestycyjnych
AI łączy sentyment i wzorce techniczne, dając rekomendacje w trzech kategoriach: „warto przyjrzeć się bliżej" / „obserwuj" / „na razie zignoruj"

:::li Archiwum w Feishu
Ostateczne wyniki są automatycznie zapisywane w tabeli wielowymiarowej Feishu, wraz z nazwą spółki, opisem zdarzenia, wynikiem sentymentu i zalecaną czynnością
:::
:::

:::
:::
::::

## Podstawowa konfiguracja

x claw obsługuje wiele platform IM. Podstawową konfigurację znajdziesz w [integracji z Telegram](/pl/mod/claw/2-en.md).

### Konfiguracja silnika Agenta AI

```bash
x agent --cfg zero_harness=claude
```

### Ustawienie cyklicznego zadania pobierania
Skorzystaj z systemowego crona lub z harmonogramu zadań x claw, aby uruchamiać pobieranie i analizę codziennie o 9:00, przed otwarciem rynku

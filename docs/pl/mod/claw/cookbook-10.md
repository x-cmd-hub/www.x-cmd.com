---
url: /pl/mod/claw/cookbook-10.md
---

# Serwer padł? x claw natychmiast analizuje przyczynę i wysyła powiadomienie do Feishu

Dla SRE-ów, inżynierów DevOps czy niezależnych deweloperów dbających o stabilność serwerów nic nie jest gorsze niż alert o trzeciej w nocy albo awaria usługi bez żadnego wskazania, od czego zacząć debugowanie. Tradycyjny monitoring jest albo zbyt spóźniony — użytkownicy już odczuli problem — albo zbyt ubogi, by dać jakikolwiek użyteczny kontekst.

## System monitoringu i alertów oparty na AI

Dzięki x claw możesz zamienić Feishu w **inteligentny hub monitoringu** — pozwól x claw obserwować Twoje systemy i analizować problemy.

::::ul
:::li Automatyczne wykrywanie anomalii
Skrypt w tle działa na Twoim serwerze; x claw stale monitoruje CPU, pamięć, dysk i czasy odpowiedzi API — alert powstaje w momencie, gdy coś pójdzie nie tak

:::li Inteligentna analiza logów
Po wykryciu anomalii x claw pobiera odpowiednie fragmenty logów sprzed i po zdarzeniu i wzywa duży model językowy do analizy przyczyny — oceniając, czy to OOM, skok ruchu, czy nieskończona pętla

:::li Bogate karty powiadomień w Feishu
x claw zestawia analizę w uporządkowaną kartę: dotknięta usługa, znacznik czasu, kluczowy komunikat błędu, wniosek x claw i zalecane działanie — wszystko na pierwszy rzut oka

:::li Sterowanie zdalne z telefonu
Gdy alert się uruchomi, nie musisz otwierać laptopa — wystarczy odpowiedzieć poleceniem albo dotknąć przycisku w grupie Feishu, aby uruchomić skrypt serwerowy z restartem lub inną operacją
:::
:::

:::
:::
::::

## Podstawowa konfiguracja

x claw obsługuje wiele platform IM. Podstawową konfigurację znajdziesz w [Feishu AI Agent](/pl/mod/claw/2-cn.md).

## Efekty

**Czas reakcji na awarię: godziny → minuty**

1. Występuje OOM — x claw wykrywa go w ciągu 30 sekund
2. x claw przechwytuje istotne logi i analizuje: wysoka współbieżność spowodowała przepełnienie pamięci
3. Grupa Feishu otrzymuje bogatą kartę alertu z pełnym kontekstem i planem działania
4. SRE obsługuje sprawę z telefonu jednym dotknięciem restartując usługę; usługa wraca do pracy w 2 minuty

**Bezpieczeństwo z udziałem człowieka**

- x claw dostarcza analizę, decyzję podejmuje człowiek — co unika ryzyka uszkodzenia danych przy ślepych automatycznych restartach
- Wszystkie operacje zdalne są logowane w grupie — możliwe do prześledzenia i audytowalne

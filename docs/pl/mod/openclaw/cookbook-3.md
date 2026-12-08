---
url: /pl/mod/openclaw/cookbook-3.md
---

# Konfiguracja 2: podłącz OpenClaw do oprogramowania czatu 🦞

::: danger ⚠️ Alarm bezpieczeństwa
OpenClaw (dawniej Clawdbot) i funkcje związane z agentami mogą stwarzać pewne ryzyko.<br>Aby zapobiec wymknięciu się agentów spod kontroli lub ich ciągłemu działaniu, X-CMD udostępnia narzędzie "ostatniej szansy" [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie może działać jak "hamulec awaryjny" i wykonać następujące operacje:
- Wymuszone wyłączenie: natychmiast zatrzymuje wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Dokładne czyszczenie: czyści oryginalny katalog wykonania, eliminując ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] Nie uruchamiaj clawdbot openclaw jako root! x-cmd 0.7.15, jedno polecenie zabija wszystkie działające agenty](https://x-cmd.com/blog/260201)
:::

Gratulacje, doszedłeś do ostatniego kroku konfiguracji. Ten może wymagać trochę więcej cierpliwości.

Sedno OpenClaw stanowi **Gateway**. Niezależnie od tego, z jakim oprogramowaniem się połączysz, wszystkie informacje ostatecznie zbiegną się w tym gatewayu i zostaną przez niego przetworzone.

Na początek zalecamy WhatsApp i Telegram; jeśli łączysz się z Chin kontynentalnych, zalecamy Feishu (Lark) i WeChat Work.

## 1. Przewodnik po wyborze platformy czatu

Z punktu widzenia łatwości użycia i bogactwa funkcji porównaliśmy popularne kanały:

| Oprogramowanie czatu | Trudność konfiguracji | Własny serwer | Uwagi |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (Zeskanuj, aby używać) | Nie wymagany | To najprostsza metoda konfiguracji -- Uwaga: niedostępne w Chinach kontynentalnych |
| **Telegram** | ⭐⭐ (Wymaga konfiguracji bota) | Nie wymagany | Po skonfigurowaniu tego bota zyskasz wiele innych sposobów na wykorzystanie x-cmd i innych agentów, zdecydowanie zalecane -- Uwaga: niedostępne w Chinach kontynentalnych |
| **Discord** | ⭐⭐⭐ (Tryb dewelopera) | Nie wymagany | Wymaga utworzenia aplikacji Discorda, uzyskania tokenu bota i odpowiedniej konfiguracji |
| **Feishu (Lark)** | ⭐⭐⭐ | Nie wymagany | Wymaga instalacji wtyczek i konfiguracji backendu. To najlepsza metoda konfiguracji w Chinach kontynentalnych, zdecydowanie zalecana |
| **WeChat Work** | ⭐⭐⭐⭐ | **Wymagany** | Wymaga konfiguracji backendu, która jest bardziej złożona |
| **iMessage** | ⭐⭐⭐ | Nie wymagany | Uwaga: do ukończenia konfiguracji potrzebujesz dwóch kont iMessage |

![Create a bot application](/pl/image/mod/openclaw.5_2.webp)

Przygotowaliśmy samouczki dla najczęściej używanych aplikacji:

- [Podłącz WhatsApp](/pl/mod/openclaw/cookbook-4.md)
- [Podłącz Telegram](/pl/mod/openclaw/cookbook-5.md)
- [Podłącz Feishu (Lark)](/pl/mod/openclaw/cookbook-6.md)

Nasze samouczki są na bieżąco aktualizowane. Wybierz metodę, która Ci odpowiada. Więcej metod podłączania oprogramowania pojawi się później.

## 2. Kluczowe pojęcia: "niepisane zasady", które musisz znać

Zanim zaczniesz konfigurować, zrozum poniższą logikę projektową OpenClaw:

### 🔒 Bezpieczne parowanie

Aby Twój bot nie był nękany przez obcych, OpenClaw domyślnie włącza **tryb parowania**.

*   **Pierwszy kontakt**: gdy po raz pierwszy wyślesz wiadomość do bota na nowym kanale (np. w Telegramie), bot zwróci kod parowania.
*   **Potwierdzenie autoryzacji**: musisz wykonać `openclaw pairing approve <channel> <code>` na maszynie hosta OpenClaw, aby nawiązać połączenie.

![Secure Pairing](/pl/image/mod/openclaw.5_4.webp)

### 🤖 Niezależne rozmowy a izolacja czatu grupowego

*   **Wiadomości prywatne (DM)**: domyślnie korzystają ze wspólnej sesji `main` Agenta.
*   **Czaty grupowe (Groups)**: każda grupa ma własny identyfikator sesji, aby zapobiec mieszaniu kontekstu.
*   **Odpowiedź na wzmiankę**: w czatach grupowych OpenClaw zwykle musi zostać **@wspomniany**, aby odpowiedzieć, co zapobiega spamowaniu.

## Najczęściej zadawane pytania

### Q1: Czy mogę wybrać tylko jedno oprogramowanie czatu?

Nie, możesz skonfigurować kilka narzędzi czatu jednocześnie. OpenClaw określa każde połączenie z innym oprogramowaniem czatu mianem kanału.

### Q2: Dlaczego mój bot mi nie odpowiada?

Przejdź przez usterki w następującej kolejności:

1.  **Uruchom `openclaw doctor`**: to najlepsze narzędzie do autodiagnozy, które znajdzie większość błędów konfiguracji.
2.  **Sprawdź Intent**: jeśli to Discord, upewnij się, że Message Content Intent jest włączone.
3.  **Sprawdź parowanie**: zobacz, czy terminal czeka na wpisanie `pairing approve`.

### Q3: Czy mogę z tego korzystać bez konfigurowania oprogramowania czatu?

Tak, możesz wysyłać wiadomości do bota bezpośrednio przez backend OpenClaw. Musisz jednak skonfigurować hasło, a jeśli działa on w sieci publicznej lub niezabezpieczonej, najlepiej skonfigurować SSL. Szczegóły znajdziesz w Konfiguracji 1.

---
url: /pl/mod/codex/cookbook-3.md
---

# Jak `x codex` integruje modele zewnętrzne

Domyślnie Codex używa modeli z rodziny ChatGPT od OpenAI. Dla użytkowników w Chinach kontynentalnych dostęp do ChatGPT może napotykać ograniczenia sieciowe lub kontowe. Moduł `x codex` udostępnia podpolecenia takie jak `zhipu` i `minimax`, pozwalając przełączyć Codex na zewnętrzne modele z Chin, takie jak Zhipu AI i MiniMax — bez VPN i bez konta zagranicznego, z szybszymi odpowiedziami i stabilniejszym dostępem.

Poniżej opisano sposób integracji dla każdego dostawcy.

## Integracja z Zhipu AI

Zhipu AI to jeden z największych dostawców dużych modeli w Chinach. Rodzina modeli GLM (na przykład GLM-5.3) sprawdza się w generowaniu kodu, odpowiedzi na pytania wiedzy i podobnych zadaniach.

### Uzyskaj API Key Zhipu

::::ol
:::li Zarejestruj się i zaloguj na Open Platform Zhipu AI
Odwiedź [Open Platform Zhipu AI](https://bigmodel.cn/usercenter/proj-mgmt/apikeys), aby utworzyć konto.
:::

:::li Utwórz API Key
Wygeneruj nowy klucz na stronie „API Keys". Zalecamy tworzenie osobnych kluczy dla różnych projektów, aby ułatwić zarządzanie i śledzenie zużycia.
:::
::::

### Uruchomienie Codex i integracja z Zhipu

Po skonfigurowaniu klucza użyj skrótów dostarczanych przez x-cmd, aby uruchomić.

::::ol
:::li Skonfiguruj Zhipu przez x-cmd
```bash
x zhipu init
# Albo ustaw ręcznie: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Uruchom Codex
```bash
x codex zhipu
```
:::
::::

Możesz też uruchomić bezpośrednio przez zmienną środowiskową:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## Integracja z MiniMax

### Uzyskaj API Key MiniMax

::::ol
:::li Odwiedź MiniMax Console
Odwiedź [MiniMax Console](https://platform.minimaxi.com/user-center/basic-information/interface-key), aby utworzyć konto.
:::

:::li Utwórz API Key
Wygeneruj nowy klucz w ustawieniach swojego konta.
:::
::::

### Uruchomienie Codex i integracja z MiniMax-M3

Po skonfigurowaniu klucza użyj skrótów dostarczanych przez x-cmd, aby uruchomić.

::::ol
:::li Skonfiguruj MiniMax przez x-cmd
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Uruchom Codex
```bash
x codex minimax
```
:::
::::

Możesz też uruchomić bezpośrednio przez zmienną środowiskową:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

Po skonfigurowaniu Codex będzie obsługiwał żądania programistyczne modelem odpowiedniego dostawcy. Interakcja jest niemal identyczna jak w przypadku natywnych modeli ChatGPT, bez konieczności uczenia się nowych operacji w wierszu poleceń.

---
url: /pl/mod/deepseek/cookbook-1.md
---

# x deepseek - integracja usługi AI DeepSeek z wierszem poleceń

## Uzyskanie API KEY DeepSeek

Nowym użytkownikom `DeepSeek` udostępnia bezpłatny limit API o wartości `10` RMB, aby mogli wypróbować swoją usługę AI.

::: tip
Po zarejestrowaniu się i zalogowaniu na konto DeepSeek uzyskasz API Key pod adresem https://platform.deepseek.com/api_keys
:::

Po zarejestrowaniu się i zalogowaniu na konto `DeepSeek` uzyskasz `DeepSeek API Key` pod adresem [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys).

Kroki są następujące:

::::ol
:::li Odwiedź stronę API Keys
Wejdź na stronę [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)
:::

:::li Utwórz nowy API Key
Kliknij opcję `API keys` w lewym menu -> kliknij przycisk `Create new API key`
![deepseek.api_key_1.webp](/pl/image/mod/deepseek.api_key_1.webp)
:::

:::li Wypełnij nazwę i utwórz
Wypełnij pole `Name` w formularzu -> kliknij przycisk `Create API key`
![deepseek.api_key_2.webp](/pl/image/mod/deepseek.api_key_2.webp)
:::

:::li Skopiuj API Key
Po udanym utworzeniu kliknij przycisk `Copy`, aby skopiować `API keys` do schowka
![deepseek.api_key_3.webp](/pl/image/mod/deepseek.api_key_3.webp)
:::
::::
::: warning
Zachowaj swój API Key w bezpieczeństwie i nie udostępniaj go.
:::

## Inicjalizacja konfiguracji x-cmd deepseek

`x-cmd` udostępnia wygodne polecenia do konfiguracji usługi `DeepSeek` i korzystania z funkcji `AI` DeepSeek bezpośrednio z wiersza poleceń.

Uruchom poniższe polecenie, aby szybko zakończyć konfigurację:

```sh
x deepseek init
```

![init.webp](/pl/image/mod/deepseek.init.webp)

Po uruchomieniu tego polecenia zobaczysz interfejs konfiguracyjny TUI. W tym interfejsie wystarczy wkleić uzyskany `DeepSeek API Key` w wyznaczonym miejscu, a następnie przejść do `execute` i nacisnąć Enter, aby zakończyć konfigurację.

## Korzystanie z usługi AI DeepSeek

`x-cmd` udostępnia polecenie `@ds`, aby korzystać z usługi `AI` DeepSeek w wierszu poleceń.

::::ul
:::li Szybka pomoc i odpowiedzi
```sh
@ds "Jedno polecenie: zmień właściciela pliku"
```
![deepseek.chat_1](/pl/image/mod/deepseek.chat_1.en.webp)
:::

:::li Interpretowanie plików kodu
```sh
@ds -f ./code.py "Sprawdź, czy kod może mieć jakieś problemy"
```
![deepseek.chat_2](/pl/image/mod/deepseek.chat_2.en.webp)
:::

:::li Analiza wyników wykonania poleceń
```sh
jq --help | @ds
jq --help | @ds "Jak wyodrębnić wartości konkretnych pól z plików JSON"
```
![deepseek.chat_3](/pl/image/mod/deepseek.chat_3.en.webp)
:::
::::

W powyższy sposób możesz włączyć `DeepSeek AI` w swój przepływ pracy, dzięki czemu `DeepSeek AI` będzie dostępny zawsze i wszędzie podczas pracy.

---

[Więcej] Jeśli chcesz dowiedzieć się więcej o module deepseek, odwiedź oficjalną stronę x-cmd — x-cmd.com/mod/deepseek

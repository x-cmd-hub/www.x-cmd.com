---
url: /pl/mod/feishu/login.md
---
# x feishu login

Zaloguj się, aby utworzyć bota Feishu przez skanowanie kodu QR


::: tip Logowanie bota Feishu (x feishu login)
Zastosowanie: utworzenie inteligentnego bota Feishu przez zeskanowanie kodu QR aplikacją Feishu

To polecenie pobiera app_id i app_secret i automatycznie zapisuje je w konfiguracji

Po udanym logowaniu możesz od razu korzystać z funkcji inteligentnego bota



Automatyczne wykrywanie środowiska uruchomieniowego:

  Terminal interaktywny - tryb blokujący, czeka na skan kodu QR i zapisuje konfigurację

  Poza terminalem (agent/rura) - tryb nieblokujący, natychmiast zwraca kod QR i sesję



Przepływ pracy agenta:
  1. x feishu login          - Pobierz kod QR
  2. x feishu login --check   - Sprawdź status; zapisuje konfigurację po udanym skanie
:::


## Przykłady

Zeskanuj kod QR, aby się zalogować i utworzyć bota Feishu

```sh
x feishu login
```

Sprawdź stan logowania (tryb agenta)

```sh
x feishu login --check
```

## Użycie

```sh
x feishu login
```
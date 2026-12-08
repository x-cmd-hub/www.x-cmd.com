---
url: /pl/mod/discord/cookbook-1.md
---

# x discord - Wysyłanie wiadomości przez bota grupowego Discord

## Inicjalizacja konfiguracji i ustawienie adresu Webhook

Aby zacząć wysyłać wiadomości przez bota grupowego Discorda, musisz najpierw uzyskać adres Webhook. Postępuj zgodnie z poniższymi krokami:

::::ol
:::li Wejdź w ustawienia kanału
Na swoim serwerze Discorda znajdź kanał, na który chcesz wysyłać wiadomości
:::

:::li Otwórz ustawienia
Kliknij ikonę koła zębatego (ustawienia) w prawym górnym rogu kanału
:::

:::li Utwórz webhook
Wybierz „Webhook” w menu po lewej -> kliknij „Create Webhook”
:::

:::li Skonfiguruj i zapisz
Ustaw nazwę i awatar swojego webhooka (opcjonalnie), a następnie kliknij „Create”. Zobaczysz wygenerowany adres webhooka
:::
::::

Po uzyskaniu adresu Webhook możesz użyć polecenia `init`, aby wkleić adres webhook w wyznaczonym miejscu i szybko zakończyć konfigurację początkową.

```sh
x discord init
```

**demo obrazu discord**

::: tip
Możesz też dodać adres Webhook, uruchamiając następujące polecenie
:::

Możesz też dodać adres Webhook, uruchamiając następujące polecenie:

```sh
x discord --cfg webhook=<webhook_URL>
```

## Wysyłanie prostych wiadomości tekstowych

Po zakończeniu konfiguracji początkowej możesz łatwo wysyłać wiadomości na kanał Discorda, wskazując treść wiadomości.

```sh
x discord send --text "nowa wersja x-cmd została pomyślnie wydana!"
```

**demo obrazu discord**

## Wysyłanie osadzonych wiadomości (karta)

Discord obsługuje bogatsze typy wiadomości, takie jak wiadomości osadzone (karta), które mogą zawierać tytuły, opisy, obrazy, pola i inne informacje.

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "Nowa wersja opublikowana!" \
  --description "x-cmd: nowa wersja v1.0.0 opublikowana pomyślnie!" \
  --url "https://x-cmd.com" \
  --color 16711680  # Czerwony
```

**demo obrazu discord**

## Wysyłanie plików

Możesz użyć parametru `--file`, aby wysłać lokalne pliki na kanał Discorda.

```sh
x discord send --file --file_path ./my_image.png
```

**demo obrazu discord**

## Wysyłanie wiadomości za pomocą różnych botów grupowych

`x discord` pozwala w razie potrzeby wybierać różne boty grupowe do wysyłania wiadomości.

### Użycie parametru `--webhook`

Jeśli chcesz tymczasowo użyć adresu webhook innego bota grupowego, możesz użyć parametru `--webhook`.

```sh
x discord send --text --webhook <webhook> "Test"
```

**demo obrazu discord**

### Użycie profilu z pliku konfiguracyjnego

::: tip
Zarządzaj różnymi botami Discorda za pomocą plików konfiguracyjnych
:::

Możesz też zarządzać różnymi botami Discorda za pomocą plików konfiguracyjnych.
Najpierw utwórz profil o nazwie `mybot` i zapisz w nim wskazany `<webhook>`:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

Następnie możesz wysyłać wiadomości, używając adresu webhook skonfigurowanego w profilu `mybot`:

```sh
# prefiks `:` służy do wskazania profilu, którego chcesz użyć
x discord :mybot send --text "Test"
```

**demo obrazu discord**

Dzięki tej metodzie możesz szybko przełączać się na innych botów bez modyfikowania konfiguracji globalnej.

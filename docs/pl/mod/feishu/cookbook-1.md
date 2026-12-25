---
url: /pl/mod/feishu/cookbook-1.md
---

# x feishu - Wysyłanie wiadomości przez bota grupowego Feishu

## Inicjalizacja konfiguracji i ustawienie adresu Webhook

Aby zacząć wysyłać wiadomości przez bota grupowego Feishu, musisz najpierw uzyskać adres Webhook. Postępuj zgodnie z poniższymi krokami:

::::ol
:::li Dodaj bota
W swojej grupie Feishu kliknij przycisk „...” w prawym górnym rogu
:::

:::li Wybierz dodanie bota
Wybierz „Add Bot”
:::

:::li Wybierz bota niestandardowego
Wybierz „Custom Bot”
:::

:::li Utwórz i pobierz adres
Po pomyślnym utworzeniu adres webhook znajdziesz na stronie szczegółów bota (uwaga: wybierz bota w wersji `v3`)
:::
::::

Po uzyskaniu adresu Webhook możesz użyć polecenia `init`, aby wkleić adres webhook w wyznaczonym miejscu i szybko zakończyć konfigurację początkową.

```sh
x feishu init
```

**demo obrazu**

Możesz też dodać adres Webhook, uruchamiając następujące polecenie:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## Wysyłanie prostych wiadomości tekstowych

Po zakończeniu konfiguracji początkowej możesz łatwo wysyłać wiadomości na czacie grupy, wskazując typ i treść wiadomości.

```sh
x feishu send --text "x-cmd: nowa wersja opublikowana pomyślnie"
```

**demo obrazu**

## Wysyłanie wiadomości bogatych w treść

Boty Feishu obsługują wysyłanie wiadomości bogatych w treść, zawierających tekst, obrazy, linki i inne elementy.

```sh
x feishu send --richtext \
   --title "Demo feishu"  \
   --text "Witaj na stronie x-cmd — szczegóły tam." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**demo obrazu**

## Wysyłanie wiadomości z obrazem

Wiadomości z obrazem możesz wysyłać za pomocą `image_key`. `image_key` należy uzyskać przez interfejs przesyłania obrazów Feishu.

```sh
x feishu send --image --image_key <image_key>
```

**demo obrazu**

## Wysyłanie kart udostępniania grupy

Możesz udostępniać karty grup grupom Feishu.

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**demo obrazu**

## Wysyłanie wiadomości za pomocą różnych botów grupowych

`x feishu` pozwala w razie potrzeby wybierać różne boty grupowe do wysyłania wiadomości.

### Użycie parametru `--webhook`

Jeśli chcesz tymczasowo użyć adresu webhook innego bota grupowego, możesz użyć parametru `--webhook`.

```sh
x feishu send --text --webhook <webhook> "Test"
```

**demo obrazu**

### Użycie profilu z pliku konfiguracyjnego

Możesz też zarządzać różnymi botami grupowymi za pomocą plików konfiguracyjnych.
Najpierw utwórz profil o nazwie `xbot` i zapisz w nim wskazany `<webhook>`:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

Następnie możesz wysyłać wiadomości, używając adresu webhook skonfigurowanego w profilu `xbot`:

```sh
# prefiks `:` służy do wskazania profilu, którego chcesz użyć
x feishu :xbot send --text "Test"
```

**demo obrazu**

Dzięki tej metodzie możesz szybko przełączać się na innych botów bez modyfikowania konfiguracji globalnej.

::: warning
Pamiętaj, aby podmienić wszystkie `/image/mod/feishu.*.webp` na rzeczywiste ścieżki i nazwy plików obrazów.
:::

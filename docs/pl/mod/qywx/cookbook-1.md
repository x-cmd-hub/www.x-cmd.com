---
url: /pl/mod/qywx/cookbook-1.md
---

# x qywx - wysyłanie wiadomości przez bota grupowego

## Konfiguracja początkowa: ustawienie adresu Webhook

Aby zacząć wysyłać wiadomości przez boty grupowe, musisz najpierw uzyskać adres Webhook. Wykonaj poniższe kroki:

::::ul
:::li Dodaj bota
W czacie grupy WeCom kliknij przycisk "..." w prawym górnym rogu
:::

:::li Wybierz dodanie bota grupowego
Wybierz "Add Group Bot"
:::

:::li Pobierz adres Webhook
Po pomyślnym utworzeniu znajdziesz adres Webhook na stronie szczegółów bota
:::
::::

Po uzyskaniu adresu Webhook użyj polecenia `init` i wklej adres Webhook we wskazanym miejscu, aby szybko ukończyć konfigurację początkową.

```sh
x qywx init
```

![x qywx init](/pl/image/mod/qywx.init.webp)

::: tip
Adres Webhook możesz też dodać, wykonując poniższe polecenie
:::

Ewentualnie adres Webhook możesz dodać poleceniem:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## Wysyłanie prostych wiadomości tekstowych

Po ukończeniu konfiguracji początkowej możesz łatwo wysyłać wiadomości na czat grupowy, wskazując typ i treść wiadomości.

```sh
x qywx send --text "nowa wersja x-cmd została pomyślnie wydana"
```

![x qywx send --text](/pl/image/mod/qywx.1_1.webp)
![text](/pl/image/mod/qywx.1_2.webp)

## Wysyłanie wiadomości Markdown

Jeśli chcesz wysyłać wiadomości w bardziej sformatowanej formie, możesz użyć formatu Markdown.

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/pl/image/mod/qywx.2_1.webp)
![markdown](/pl/image/mod/qywx.2_2.webp)

## Wysyłanie wiadomości rich text

Jeśli chcesz wysyłać wiadomości rich text zawierające obrazy i odnośniki, użyj poniższego polecenia:

```sh
x qywx send --richtext \
   --title "Demo qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Witaj na stronie x-cmd, tam znajdziesz szczegóły."
```

![x qywx send --richtext](/pl/image/mod/qywx.3_1.webp)
![richtext](/pl/image/mod/qywx.3_2.webp)

## Wysyłanie wiadomości za pomocą różnych botów grupowych

`x qywx` może w razie potrzeby wysyłać wiadomości za pomocą różnych botów grupowych.

### Użycie parametru `--webhook`

Jeśli chcesz tymczasowo skorzystać z adresu Webhook innego bota grupowego, użyj parametru `--webhook`.

```sh
x qywx send --text --webhook <webhook> "Test"
```

![x qywx send --webhook](/pl/image/mod/qywx.4_1.webp)

### Użycie profilu konfiguracji

Możesz też zarządzać różnymi botami grupowymi za pomocą profili konfiguracji.
Najpierw utwórz profil o nazwie xbot i zapisz w nim wskazany `<webhook>`:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

Następnie możesz wysyłać wiadomości, używając adresu Webhook skonfigurowanego w profilu `xbot`:

```sh
# prefiks `:` wskazuje, którego profilu użyć
x qywx :xbot send --text "Test"
```

![x qywx :xbot](/pl/image/mod/qywx.5_1.webp)
![xbot](/pl/image/mod/qywx.5_2.webp)

Dzięki temu możesz szybko przełączać się na innych botów bez modyfikowania konfiguracji globalnej.

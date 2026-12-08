---
url: /pl/mod/dingtalk/cookbook-1.md
---

# x dingtalk - Wysyłanie wiadomości przez bota grupowego DingTalk

## Inicjalizacja konfiguracji i ustawienie adresu Webhook

Aby zacząć wysyłać wiadomości przez bota grupowego DingTalk, musisz najpierw uzyskać adres Webhook. Postępuj zgodnie z poniższymi krokami:

::::ul
:::li Dodaj bota
W swojej grupie DingTalk kliknij przycisk „...” w prawym górnym rogu
:::

:::li Wybierz inteligentnego asystenta grupy
Wybierz „Smart Group Assistant” -> „Add Bot”
:::

:::li Utwórz bota niestandardowego
Wybierz „Custom Bot” i postępuj zgodnie z podpowiedziami, aby dokończyć tworzenie. Po pomyślnym utworzeniu adres webhook znajdziesz na stronie szczegółów bota
:::
::::

Po uzyskaniu adresu Webhook możesz użyć polecenia `init`, aby wkleić adres webhook w wyznaczonym miejscu i szybko zakończyć konfigurację początkową.

```sh
x dingtalk init
```

**demo obrazu**

Możesz też dodać adres Webhook, uruchamiając następujące polecenie:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## Wysyłanie prostych wiadomości tekstowych

Po zakończeniu konfiguracji początkowej możesz łatwo wysyłać wiadomości na czacie grupy, wskazując typ i treść wiadomości.

```sh
x dingtalk send --text "nowa wersja x-cmd została pomyślnie wydana"
```

**demo obrazu**

## Wysyłanie wiadomości w Markdown

Jeśli chcesz wysyłać wiadomości w bardziej uporządkowanej formie, możesz użyć formatu Markdown.

```sh
x dingtalk send --markdown --title "x-cmd — nowa wersja" "## ✅ x-cmd: nowa wersja v1.0.0 opublikowana pomyślnie <at>all</at>\nCi, którzy zainstalowali **x-cmd**, zaktualizujcie się szybko za pomocą `x upgrade`!\n>Strona: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
Uwaga: składnia Markdown w DingTalku może się nieznacznie różnić od innych platform. `@all` wymaga użycia `<at>all</at>` lub podobnej składni.
:::

**demo obrazu**

## Wysyłanie wiadomości z linkiem

DingTalk obsługuje również wiadomości z linkiem, co ułatwia użytkownikom szybki dostęp do powiązanych zasobów.

```sh
x dingtalk send --link \
  --title "Oficjalna strona x-cmd" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "Witaj na oficjalnej stronie x-cmd!"
```

**demo obrazu**

## Wysyłanie wiadomości bogatych w treść (ActionCard)

Wiadomości bogate w treść w DingTalku mają zwykle postać ActionCard, która może zawierać elementy interaktywne, takie jak przyciski.

```sh
x dingtalk send --sing_action \
  --title "x-cmd — nowa wersja" \
  --text "x-cmd opublikował nową wersję, zaktualizuj się już teraz!" \
  --btn "Zobacz szczegóły" "https://x-cmd.com"
```

::: tip
To pokazuje ActionCard z jednym przyciskiem. Możesz też użyć `--multi_action`, aby wysłać ActionCard z wieloma przyciskami.
:::

**demo obrazu**

## Wysyłanie wiadomości za pomocą różnych botów grupowych

`x dingtalk` obsługuje również wysyłanie wiadomości za pomocą różnych botów grupowych, podobnie jak `x qywx`. Możesz użyć parametru `--webhook`, aby tymczasowo wskazać adres webhook, albo zarządzać wieloma botami przez pliki konfiguracyjne. (Część dotycząca pliku konfiguracyjnego jest taka sama jak w qywx — zajrzyj do rozdziału o qywx).

Dzięki powyższym krokom możesz wygodnie używać `x dingtalk` do wysyłania różnych rodzajów wiadomości do swoich grup DingTalk. Pamiętaj, aby podmienić przykładowe ścieżki obrazów na rzeczywiste, działające linki do obrazów.

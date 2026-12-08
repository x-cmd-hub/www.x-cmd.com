---
url: /pl/mod/cowsay/cookbook-1.md
---

# x cowsay - Niech Twój terminal przemówi

Nadal używasz monotonnego wyjścia tekstowego? Chcesz dodać trochę zabawy i osobowości swojemu interfejsowi wiersza poleceń? Polecenie `x cowsay` to Twoja tajna broń! To zabawny moduł z grafiką ASCII, który pozwala urocje krowie ASCII (albo pingwinowi Tux — zobaczymy go później!) wypowiedzieć Twoją wiadomość w dymku w terminalu. Niezależnie od tego, czy chcesz zaskoczyć kolegów, czy dodać humor do wyjścia skryptu, `x cowsay` poradzi sobie z tym bez problemu.

## Klasyczna krowa, odezwij się!

Najbardziej podstawowe i klasyczne użycie to krowa ASCII wypowiadająca to, co wskażesz. Na przykład chcesz, żeby powiedziała „Hello world!"? Proste:

```sh
x cowsay 'Hello world!'
```

Po wykonaniu zobaczysz w terminalu:

![cowsay.1_1](/pl/image/mod/cowsay.1_1.webp)

::: tip
W terminalach obsługujących kolory x-cmd dodaje krowie kolory tęczy
:::

Czyż nie jest zabawne? Miniaturowa krowa w dymku sprawia, że zwykłe wiadomości tekstowe stają się od razu barwne. A jeśli uruchomisz to bezpośrednio w terminalu obsługującym kolory, `x-cmd` doda krowie kolory tęczy, dzięki czemu będzie jeszcze bardziej rzucająca się w oczy!

## Nie tylko krowy — przybywa pingwin Tux!

Jeśli krowy są dla Ciebie trochę monotonne, albo jeśli jesteś wiernym fanem Linuksa, `x cowsay` przygotował dla Ciebie także uroczego pingwina Tux! Wystarczy dodać parametr `tux` przed wiadomością:

```sh
x cowsay tux 'Hello world!'
```

Teraz w terminalu pojawi się pingwin Tux z Twoją wiadomością „Hello world!":

![cowsay.1_2](/pl/image/mod/cowsay.1_2.webp)

::: tip
Podobnie Tux także zostanie ubrany w kolory tęczy w terminalach obsługujących kolory
:::

Twój terminal natychmiast wypełnia się klimatem geeków!

## Podsumowanie

`x cowsay` to proste, a zarazem zabawne polecenie. Nie tylko dodaje koloru Twojej codziennej pracy w wierszu poleceń, ale też daje wyjątkowy sposób komunikowania się z użytkownikami przy pisaniu skryptów. Śmiało wypróbuj je i niech Twój terminal także „przemówi"!

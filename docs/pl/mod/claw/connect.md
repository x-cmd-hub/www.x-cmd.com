---
url: /pl/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

Połącz się z jedną lub wieloma platformami IM i aktywuj kanał nasłuchu wiadomości. Obsługuje wiele platform jednocześnie.


::: tip
Automatycznie zapewnia, że przed połączeniem uruchomiona jest odpowiednia usługa w tle dla danego IM. Usługa w tle uruchamia się automatycznie przy połączeniu i zatrzymuje przy rozłączeniu.
:::

::: tip
Przy łączeniu z grupą Feishu chatid to identyfikator grupy zaczynający się od oc_. Użyj `x feishu group ls`, aby wypisać dostępne grupy i ich identyfikatory. Najpierw upewnij się, że aplikacja Feishu jest skonfigurowana (x feishu init).
:::

::: tip
Wyświetl aktywne połączenia za pomocą `x claw connect --ls`
:::


## Przykłady

Scenariusz: Po uruchomieniu usługi połącz naraz WeChat, Telegram i wszystkie grupy Feishu

```sh
x claw connect weixin telegram feishu:groups
```

Scenariusz: W razie potrzeby połącz się z konkretną grupą Feishu (np. w celu konkretnej dyskusji)

```sh
x claw connect feishu:oc_xxx
```

Scenariusz: Połącz tylko WeChat, odpowiednie dla konfiguracji z jedną platformą

```sh
x claw connect weixin
```

Scenariusz: Sprawdź, które połączenia IM są obecnie aktywne

```sh
x claw connect --ls
```

## Użycie

```sh
x claw connect [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator platformy IM, można podać kilka. Format to `im` lub `im:chatid`.
weixin, telegram, qywx można używać bezpośrednio; feishu wymaga chatid, na przykład `feishu:groups` lub `feishu:oc_xxx`.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ls` | Wypisuje aktualnie aktywne połączenia |

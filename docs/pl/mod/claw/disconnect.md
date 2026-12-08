---
url: /pl/mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

Rozłącz się z jedną lub wieloma platformami IM i zatrzymaj nasłuch wiadomości. Obsługuje wiele platform jednocześnie.

## Przykłady

Scenariusz: tymczasowo odłącz grupy WeChat, Telegram i Feishu, pozostawiając usługę uruchomioną

```sh
x claw disconnect weixin telegram feishu:groups
```

Scenariusz: Odłącz tylko jedną konkretną grupę Feishu, nie wpływając na pozostałe

```sh
x claw disconnect feishu:oc_xxx
```

Scenariusz: Całkowicie odłącz wszystkie połączenia WeChat

```sh
x claw disconnect weixin
```

## Użycie

```sh
x claw disconnect <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator platformy komunikacyjnej, można podać wiele. Ten sam format co connect: `im` lub `im:chatid`.

    Pominięcie chatid odłącza wszystkie połączenia tej platformy.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |

---
url: /pl/mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

Uruchom usługę x claw w tle


::: tip Uruchamia tylko demon x-claw-service; żadna platforma komunikacyjna nie jest łączona automatycznie.
Po uruchomieniu połącz platformę poleceniem `x claw connect <im>`, np.:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Jeśli istnieją aktywne czaty, heartbeat usługi utrzyma je połączone.



    W przeciwnym razie zalogowana zostanie zalecana gotowa platforma.
:::


## Przykłady

Scenariusz: Uruchom usługę claw w tle

```sh
x claw start
```

Scenariusz: Ręcznie połączyć WeChat po uruchomieniu usługi

```sh
x claw connect weixin
```

Scenariusz: Ręcznie połączyć wszystkie grupy Feishu po uruchomieniu usługi

```sh
x claw connect feishu:groups
```

## Użycie

```sh
x claw start
```
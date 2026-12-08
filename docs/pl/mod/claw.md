---
url: /pl/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

Podłącz swoją AI (Claude, Kimi, Codex itd.) do WeChat, Qywx, Feishu i Telegram.

Wspomnij bota na czacie grupowym, a AI samodzielnie przeszuka źródła, napisze kod, przetworzy dane i odeśle wyniki.

Wpisz po prostu x claw, aby porozmawiać z administratorem AI — zarządzać platformami, przeglądać historię czatów i ustawiać zadania cykliczne.


::: tip Wpisz x claw, aby porozmawiać z administratorem AI — zarządzaj platformami IM, przeglądaj historię czatów i ustawiaj zadania cykliczne.
x claw start uruchamia usługę w tle; następnie użyj x claw connect &lt;im&gt;, aby połączyć platformę.

x claw 'msg' do szybkich zapytań lub jednorazowych zadań bez wchodzenia w tryb interaktywny.
:::


## Przykłady

Przykład: Porozmawiać z administratorem AI

```sh
x claw
```

Przykład: Uruchom usługę claw w tle

```sh
x claw start
```

Przykład: Połącz WeChat po uruchomieniu usługi

```sh
x claw connect weixin
```

Przykład: Szybkie zapytanie w historii czatów o podsumowanie

```sh
x claw '今天飞书群有什么重要消息'
```

Przykład: Podsumuj dyskusję i wyciągnij zadania w jednym zdaniu

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

Przykład: Uruchom usługę i połącz wszystkie grupy Feishu

```sh
x claw start && x claw connect feishu:groups
```

Przykład: Sprawdź stan usługi, połączeń IM i zadań cyklicznych

```sh
x claw status
```

Przykład: Wyświetl dzienniki usługi claw

```sh
x claw log
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw start](/pl/mod/claw/start.md) | Uruchom usługę x claw w tle |
| [x claw stop](/pl/mod/claw/stop.md) | Zatrzymaj usługę x claw w tle; bot przestaje odbierać i odpowiadać |
| [x claw restart](/pl/mod/claw/restart.md) | Uruchom ponownie usługę x claw w tle i połącz ponownie platformy IM |
| [x claw service](/pl/mod/claw/service.md) | Zarządzaj usługą tła x claw |
| [x claw status](/pl/mod/claw/status.md) | Pokaż stan usługi bramy |
| [x claw log](/pl/mod/claw/log.md) | Pokaż dziennik usługi bramy (posortowany chronologicznie) |
| [x claw connect](/pl/mod/claw/connect.md) | Połącz się z jedną lub wieloma platformami IM i aktywuj kanał nasłuchu wiadomości. Obsługuje wiele platform jednocześnie. |
| [x claw disconnect](/pl/mod/claw/disconnect.md) | Rozłącz się z jedną lub wieloma platformami IM i zatrzymaj nasłuch wiadomości. Obsługuje wiele platform jednocześnie. |
| [x claw agentrequest](/pl/mod/claw/agentrequest.md) | Wyślij żądanie wiadomości do agenta AI, aby wykonał zadanie i odpowiedział w wskazanej sesji IM. |
| [x claw weixin](/pl/mod/claw/weixin.md) | Narzędzia do wyszukiwania wiadomości w WeChat |
| [x claw telegram](/pl/mod/claw/telegram.md) | Narzędzia do wyszukiwania wiadomości w Telegramie |
| [x claw feishu](/pl/mod/claw/feishu.md) | Narzędzia do wyszukiwania wiadomości w Feishu |
| [x claw cron](/pl/mod/claw/cron.md) | Zarządzanie zadaniami cyklicznymi (opakowanie x cron) |
| [x claw harness](/pl/mod/claw/harness.md) | Pokaż lub zmień domyślną powłokę agenta używaną przez claw (np. claude, codex, kimi-cli). |
| [x claw manager](/pl/mod/claw/manager.md) | Domyślna podkomenda x claw. Rozmawiaj z głównym administratorem, aby zarządzać platformami IM, historią czatu i zaplanowanymi zadaniami. |
| [x claw workspace](/pl/mod/claw/workspace.md) | Ręcznie sprawdź i zaktualizuj szablony przestrzeni roboczej |
| [x claw init](/pl/mod/claw/init.md) | Inicjuje konfigurację agenta AI wymaganą przez claw (wewnętrznie uruchamia x agent init) |
| [x claw qywx](/pl/mod/claw/qywx.md) | Narzędzia do wyszukiwania wiadomości w Qywx |

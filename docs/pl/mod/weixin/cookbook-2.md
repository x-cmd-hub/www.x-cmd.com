---
url: /pl/mod/weixin/cookbook-2.md
---

# Połącz WeChat z agentem AI

`x weixin` zapewnia dostęp do botów WeChat. Dzięki `x claw` możesz wchodzić w interakcję z agentami AI wprost z WeChat po zalogowaniu i uruchomieniu usługi bota.

## Logowanie do bota WeChat

Najpierw zaloguj się na konto bota WeChat:

```bash
x weixin login
```

![x weixin login](/pl/image/mod/weixin_login.webp)

Po udanym zalogowaniu dane uwierzytelniające są zapisywane lokalnie — nie musisz logować się ponownie przy kolejnych użyciach.

## Uruchomienie usługi

Uruchom poniższe polecenie, aby uruchomić usługę bota WeChat:

```bash
x weixin bot service start
```

Usługa działa w tle.

## Uruchomienie Claw

Następnie uruchom usługę Claw:

```bash
x claw start
```

## Pierwsze użycie

Wyślij wiadomość do **WeChatClawBot** na WeChat. `x claw` automatycznie ją odbiera, przetwarza i odpowiada przez Claude Code.

![run](/pl/image/mod/claw.1_3.webp)

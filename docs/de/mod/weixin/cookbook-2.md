---
url: /de/mod/weixin/cookbook-2.md
---

# WeChat mit einem KI-Agenten verbinden

`x weixin` stellt den Zugang zum WeChat-Bot her. Mit `x claw` kannst du nach dem Login und dem Start des Bot-Dienstes direkt aus WeChat mit KI-Agenten interagieren.

## Beim WeChat-Bot anmelden

Zuerst meldest du dich am WeChat-Bot-Konto an:

```bash
x weixin login
```

![x weixin login](/de/image/mod/weixin_login.webp)

Nach dem erfolgreichen Login werden die Zugangsdaten lokal gespeichert — bei späteren Nutzungen musst du dich nicht erneut anmelden.

## Den Dienst starten

Führe den folgenden Befehl aus, um den WeChat-Bot-Dienst zu starten:

```bash
x weixin bot service start
```

Der Dienst läuft im Hintergrund.

## Claw starten

Als Nächstes startest du den Claw-Dienst:

```bash
x claw start
```

## Loslegen

Sende in WeChat eine Nachricht an **WeChatClawBot**. `x claw` empfängt sie automatisch, verarbeitet sie und antwortet über Claude Code.

![run](/de/image/mod/claw.1_3.webp)

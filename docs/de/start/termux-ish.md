---
url: /de/start/termux-ish.md
---

# x-cmd in Termux und iSH installieren

🎯 Dieses Dokument beschreibt, wie du `x-cmd` in Termux unter Android und in iSH unter iOS installierst.

:::warning
Die Unterstützung von `x-cmd` für Termux unter Android und iSH unter iOS befindet sich noch in Entwicklung.
:::

## Ziele

Die Gründe für diese Arbeit:

1. Es ist anspruchsvoll
2. Einige Nutzer haben es schon ausprobiert und in verwandten Issues Feedback gegeben
3. In diesen Umgebungen sind die Performance-Probleme deutlicher, was hilft, die Performance wirksamer zu bewerten und zu verbessern

Ähnlich wie bei BSD-Systemen laufen die meisten Funktionen und TUI-Programme, die in Shell und AWK geschrieben sind, normal. Die Probleme konzentrieren sich hauptsächlich auf die Kompatibilität bestimmter Binärpakete.

## iOS iSH

iSH ist eine Linux-Shell-Umgebung, die auf iOS läuft und im App Store heruntergeladen werden kann.

Aktueller Stand:
- Die `pkg`-Installation hat Probleme
- Die Performance-Probleme sind deutlich (auch auf einem iPhone 14 Pro)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

Termux ist eine Linux-Shell-Umgebung, die auf Android läuft und im Google Play Store heruntergeladen werden kann.

Stimme über die Dringlichkeit der Termux-Anpassung ab: [Mehr Unterstützung für Termux?](https://github.com/x-cmd/x-cmd/discussions/218)

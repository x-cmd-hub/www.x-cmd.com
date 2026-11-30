---
url: /start/termux-ish.md
---

# Installing x-cmd in Termux and iSH

🎯 This document describes how to install `x-cmd` in Android's Termux and iOS's iSH environments.

:::warning
`x-cmd` support for Android's Termux and iOS's iSH is still under development.
:::

## Goals

Reasons for starting this work:

1. It is challenging
2. Some users have already tried and provided feedback in related issues
3. These environments have more prominent performance issues, which helps evaluate and improve performance more effectively

Similar to BSD systems, most functions and TUI programs written in Shell and AWK run normally. Issues are mainly concentrated on compatibility of certain binary packages.

## iOS iSH

iSH is a Linux shell environment running on iOS, available for download on the App Store.

Current status:
- `pkg` installation has issues
- Performance issues are prominent (even on iPhone 14 Pro)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

Termux is a Linux shell environment running on Android, available for download on the Google Play Store.

Vote on the urgency of Termux adaptation: [More Support on Termux ?](https://github.com/x-cmd/x-cmd/discussions/218)

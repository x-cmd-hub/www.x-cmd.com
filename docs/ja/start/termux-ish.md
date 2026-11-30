---
url: /ja/start/termux-ish.md
---

# Termux と iSH に x-cmd をインストールする

🎯 このドキュメントでは、Android の Termux と iOS の iSH 環境で `x-cmd` をインストールする方法を説明します。

:::warning
Android の Termux と iOS の iSH に対する `x-cmd` のサポートはまだ開発中です。
:::

## 目標

この取り組みを始めた理由は次のとおりです:

1. 難易度が高い
2. 一部の利用者がすでに試しており、関連する Issue でフィードバックを残している
3. これらの環境では性能上の問題が目立ち、性能の評価と改善をより効率よく行える

BSD システムと同様、Shell や AWK で書かれたほとんどの関数や TUI プログラムは正常に動きます。問題は主に、一部のバイナリパッケージの互換性に集中しています。

## iOS iSH

iSH は iOS 上で動く Linux シェル環境で、App Store からダウンロードできます。

現在の状態:
- `pkg` のインストールに問題があります
- 性能上の問題が顕著です (iPhone 14 Pro でも同様)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

Termux は Android 上で動く Linux シェル環境で、Google Play Store からダウンロードできます。

Termux 対応の緊急度について投票してください: [Termux のサポートを増やしてほしい?](https://github.com/x-cmd/x-cmd/discussions/218)

---
url: /ja/start/bsd.md
---

# BSD

🎯 このドキュメントでは、`FreeBSD`、`OpenBSD`、`NetBSD` などの `BSD` システムに `x-cmd` をインストールする方法を説明します。

:::warning
`BSD` システムに対する `x-cmd` のサポートはまだ開発中です
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

状況: インストールは成功しますが、一部のモジュールが正しく動きません。

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

状況:
- tar コマンドの展開に課題があり、対処が必要です
- OpenBSD は ksh を使います。ライブラリレベルのサポートは今のところ提供していません。実行環境としてポータブル版 bash が自動的にダウンロードされます

## NetBSD

状況: 開発環境の準備が必要です。

## FAQ

:::details SSH による遠隔展開でのインストール {open}
ssh で対象ホストに接続している場合は、ssh による遠隔インストールの手法を使えます。

基本原理は、x-cmd のオールインワンインストールパッケージを scp でリモートサーバーのユーザーディレクトリに配置し、展開と自動設定のトリガーを作ることです。
:::

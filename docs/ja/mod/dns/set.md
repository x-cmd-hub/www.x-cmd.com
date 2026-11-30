---
url: /ja/mod/dns/set.md
---
# x dns set

DNS サーバーを設定する（デフォルトはシステム全体。ターゲット指定時はそのターゲットを対象）


::: tip ターゲットなし: システム全体。
macOS -&gt; scutil; Windows -&gt; すべての物理アダプタ;

  Linux -&gt; 3 段フォールバック: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf。

ターゲットあり: そのターゲット単位。

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress。

IPv4 / IPv6 は自動判別。root 権限 (sudo) が必要。
:::


## 使用方法

```sh
x dns set [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file` | /etc/resolv.conf に直接書き込む（Linux のみ。NetworkManager をバイパスする） |
| `--dry-run` | 実行されるコマンドを表示するだけで、実行しない |
| `--no-ipv4` | IPv4 サーバーをスキップする |
| `--no-ipv6` | IPv6 サーバーをスキップする |

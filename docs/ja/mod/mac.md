---
url: /ja/mod/mac.md
---
# x mac

Mac モジュールは、macOS ユーザー向けに設計された便利なツールの集まりです。スクリプトによるタスクの自動化や Mac のリモート管理を便利にすることが目標です。

## 使用例

sudo の認証に指紋 (touchid) を使用し、失敗した場合はパスワード認証に戻す

```sh
x mac tidsudo enable
```

claudecode を開き、$HOME/.bitcoin、$HOME/.ssh、$HOME/Library へのアクセスを拒否する

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

エイリアス機能を有効にする。パラメータを指定しない場合はデフォルトで m となり、以後 m を x mac の代わりに使える

```sh
x mac alias enable
```

システム情報を表示する

```sh
x mac info
```

バッテリー情報を取得する

```sh
x mac b
```

出力音量を 24% に調整する

```sh
x mac vol set 24
```

ネットワーク品質をテストする

```sh
x mac net test
```

デスクトップの画面ロック

```sh
x mac lock
```

スリープモードに入る

```sh
x mac sleep
```

警告を無視して、強制的にシャットダウンした

```sh
x mac shutdown -y
```

ゴミ箱を空にする

```sh
x mac trash empty
```

ディスクの一覧を表示する

```sh
x mac disk ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac info](/ja/mod/mac/info.md) | システム情報を表示する |
| [x mac mem](/ja/mod/mac/mem.md) | システムのメモリ使用状況を表示する（vm_stat に基づく） |
| [x mac battery](/ja/mod/mac/battery.md) | バッテリー情報を取得する |
| [x mac alias](/ja/mod/mac/alias.md) | `x mac` コマンドのエイリアスを設定する |
| [x mac note](/ja/mod/mac/note.md) | Apple Notes のコマンドラインインターフェース |
| [x mac re](/ja/mod/mac/re.md) | Apple リマインダーを管理する CLI |
| [x mac lock](/ja/mod/mac/lock.md) | デスクトップのロック画面 |
| [x mac screensave](/ja/mod/mac/screensave.md) | スクリーンセーバーを起動 |
| [x mac sleep](/ja/mod/mac/sleep.md) | スリープモードに入ります |
| [x mac restart](/ja/mod/mac/restart.md) | システムを再起動 |
| [x mac logout](/ja/mod/mac/logout.md) | 現在のユーザーをログアウト |
| [x mac shutdown](/ja/mod/mac/shutdown.md) | システムをシャットダウン |
| [x mac sysctl](/ja/mod/mac/sysctl.md) | sysctl データへの迅速な対話型アクセス |
| [x mac vol](/ja/mod/mac/vol.md) | 出力音量を管理します |
| [x mac disk](/ja/mod/mac/disk.md) | ディスク管理 |
| [x mac bluetooth](/ja/mod/mac/bluetooth.md) | Bluetooth の管理 |
| [x mac proxy](/ja/mod/mac/proxy.md) | Wi-Fi ネットワークのプロキシ設定を管理。'x mac wifi proxy' のショートカット。 |
| [x mac wifi](/ja/mod/mac/wifi.md) | Wi-Fi の管理 |
| [x mac net](/ja/mod/mac/net.md) | ネットワーク管理 |
| [x mac sshd](/ja/mod/mac/sshd.md) | OpenSSH サーバを管理 |
| [x mac fw](/ja/mod/mac/fw.md) | ファイアウォールの管理 |
| [x mac ntp](/ja/mod/mac/ntp.md) | ネットワークタイムプロトコル (NTP) の設定を管理 |
| [x mac airdrop](/ja/mod/mac/airdrop.md) | AirDrop の管理 |
| [x mac vpn](/ja/mod/mac/vpn.md) | VPN 接続の管理 |
| [x mac dock](/ja/mod/mac/dock.md) | Dock を管理する |
| [x mac wallpaper](/ja/mod/mac/wallpaper.md) | デスクトップ壁紙の管理 |
| [x mac launchpad](/ja/mod/mac/launchpad.md) | Launchpad インターフェースの管理 |
| [x mac appid](/ja/mod/mac/appid.md) | /Applications ディレクトリ内のインストール済みアプリと App ID を一覧表示する |
| [x mac trash](/ja/mod/mac/trash.md) | ゴミ箱の管理 |
| [x mac as](/ja/mod/mac/as.md) | Mac App Store を管理する |
| [x mac tidsudo](/ja/mod/mac/tidsudo.md) | sudo 認証の TouchID サポートを管理する |
| [x mac systemsetup](/ja/mod/mac/systemsetup.md) | システム設定 |
| [x mac name](/ja/mod/mac/name.md) | デバイス名の管理 |
| [x mac lang](/ja/mod/mac/lang.md) | システム言語設定の管理 |
| [x mac sandbox](/ja/mod/mac/sandbox.md) | Sandbox — macOS の sandbox-exec を包むラッパーです。`-0|-1|-3|-5|-9` で基本的な権限を設定し、権限の追加や削除ができるようになりました。 |

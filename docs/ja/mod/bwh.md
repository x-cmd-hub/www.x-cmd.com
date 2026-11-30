---
url: /ja/mod/bwh.md
---
# x bwh

コマンドラインから BandwagonHost の VPS サーバーを管理します。
## はじめに



bwh モジュールは、x-cmd チームが BandwagonHost API を基盤に Shell と AWK で実装した BandwagonHost CLI モジュールです。BandwagonHost プラットフォーム上の VPS サーバーを軽量かつ効率的に管理することを目的としています。



## 主な特徴


- x-cmd のモジュール之一的 bwh モジュールは、導入してすぐ使える完全な機能と親切なコマンドライン補完を提供します。
- bwh モジュールはコマンド設計で x-cmd CLI のデザイン思想に従うため、他の x-cmd CLI との一貫性が保たれます。
- x-cmd の TUI 仕組みを使い、一貫して扱いやすいコマンドライン操作画面を提供します。
- 返ってきた情報を絞り込み統合し、より読みやすい形に整えてユーザー体験を向上させます。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh current](/ja/mod/bwh/current.md) | 現在の VPS 設定を表示または変更します。 |
| [x bwh --cfg](/ja/mod/bwh/--cfg.md) | 設定ファイルを管理します。 |
| [x bwh sshkey](/ja/mod/bwh/sshkey.md) | VPS の SSH キーを管理します。 |
| [x bwh iso](/ja/mod/bwh/iso.md) | VPS の ISO イメージを管理します。 |
| [x bwh privateip](/ja/mod/bwh/privateip.md) | VPS のプライベート IP アドレスを管理します。 |
| [x bwh info](/ja/mod/bwh/info.md) | VPS の詳細情報を表示します。 |
| [x bwh start](/ja/mod/bwh/start.md) | VPS を起動します。 |
| [x bwh stop](/ja/mod/bwh/stop.md) | VPS を停止します。 |
| [x bwh restart](/ja/mod/bwh/restart.md) | VPS を再起動します。 |
| [x bwh kill](/ja/mod/bwh/kill.md) | 応答しない VPS を強制停止します。  ご注意ください！ |
| [x bwh unsuspend](/ja/mod/bwh/unsuspend.md) | ポリシー違反により停止された VPS の停止状態を解除します。`record_id` が必要です。 |
| [x bwh clonefromexternalserver](/ja/mod/bwh/clonefromexternalserver.md) | 从外部来源克隆服务器。 |
| [x bwh sethostname](/ja/mod/bwh/sethostname.md) | VPS の新しいホスト名を設定します。 |
| [x bwh setptr](/ja/mod/bwh/setptr.md) | VPS の IP アドレスに新しい PTR（逆引き DNS）レコードを設定します。 |
| [x bwh resetrootpassword](/ja/mod/bwh/resetrootpassword.md) | VPS の新しい root パスワードを生成して設定します。 |
| [x bwh reinstall](/ja/mod/bwh/reinstall.md) | VPS のオペレーティングシステムを再インストールします。 |
| [x bwh sh](/ja/mod/bwh/sh.md) | VPS 上でシェルコマンドやスクリプトを実行します。 |
| [x bwh snapshot](/ja/mod/bwh/snapshot.md) | VPS のスナップショットを管理します。 |
| [x bwh backup](/ja/mod/bwh/backup.md) | VPS のバックアップを管理します。 |
| [x bwh migrate](/ja/mod/bwh/migrate.md) | VPS を別の場所へ移行します。 |
| [x bwh policyviolation](/ja/mod/bwh/policyviolation.md) | ポリシー違反を管理します。 |

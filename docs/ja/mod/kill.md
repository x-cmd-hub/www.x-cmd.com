---
url: /ja/mod/kill.md
---
# x kill

再帰的なプロセス終了、ポート指定の終了、シグナル一覧表示などを備えた強化版 kill コマンド

## 使用例

TUI を使用して現在のシステムで使用可能なすべてのシグナルを表示

```sh
x kill -l
```

すべてのシグナルを JSON 形式で一覧表示

```sh
x kill -l --json
```

ポート 80 と 443 で待ち受けているすべてのプロセスを終了

```sh
x kill byport
```

注意: プロセス 1234 とそのすべての子プロセスを再帰的に終了

```sh
x kill tree 1234
```

注意: KILL 信号を使用してプロセス 1234 を再帰的に終了

```sh
x kill tree -s KILL 1234
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x kill --ls](/ja/mod/kill/--ls.md) | 利用可能なシグナルを一覧表示 |
| [x kill byport](/ja/mod/kill/byport.md) | ポートを指定してプロセスを終了 (現在 80/443 ポートのみ対応) |
| [x kill byfp](/ja/mod/kill/byfp.md) | フィンガープリント検証後にプロセスを終了 |
| [x kill tree](/ja/mod/kill/tree.md) | プロセスとそのすべての子プロセスを再帰的に終了 |

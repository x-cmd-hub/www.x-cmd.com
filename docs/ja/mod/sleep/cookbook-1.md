---
url: /ja/mod/sleep/cookbook-1.md
---

# Crontab なしの定期タスク | x sleep

定期実行したいタスクがあるのに、Crontab の設定が面倒ではありませんか？構文が紛らわしくて、間違いやすいのです。

`x sleep` は x-cmd の繰り返しタスクツールです。**Crontab は不要** – コマンド一つで繰り返しタスクをまかせられます。

## クイックスタート

```bash
# 5 秒ごとにコマンドを実行
x sleep schd -i 5s -- echo "tick"

# 5 秒ごとにコマンドを実行し、10 回で停止
x sleep schd -i 5s -n 10 -- echo "tick"

# 1 時間ごとにバックアップスクリプトを実行
x sleep schd -i 1h -- backup.sh
```

- `Ctrl + C` で繰り返しタスクを停止します。
- 時間形式: `s`（秒）、`m`（分）、`h`（時間）、`d`（日）

## よくある使い方

### 使い方 1: 定期的なリマインダー（25 分ごと）

```bash
x sleep schd -i 25m -- say "休憩してください"
```

:::tip
macOS ユーザーへ: `say` コマンドは、休憩を促す音声リマインダーを出せます！
:::

### 使い方 2: ループのテスト（10 秒ごと）

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` は、5 回実行したら自動的に停止するという意味です。

### 使い方 3: ログの監視（1 秒ごと）

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Crontab との比較

| 要件 | Crontab | x sleep schd |
|-------------|---------|--------------|
| 5 秒ごと | ❌ 非対応 | `x sleep schd -i 5s cmd` |
| 1 分ごと | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| 1 時間ごと | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| 毎日 0 時 | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## FAQ

### Q: Crontab と何が違うのですか?

主な違い:
- **シンプル**: 複雑な時間構文を覚える必要がない
- **秒単位**: Crontab の最小単位は分ですが、schd は秒に対応
- **一時的**: 設定ファイルを編集する必要なし。一時的なタスクに最適
- **停止可能**: Ctrl+C でいつでも停止できます。Crontab は手作業で削除が必要

### Q: ウィンドウを閉じたらタスクは止まりますか?

はい、止まります。`x sleep schd` はフォアグラウンドプロセスとして動くので、ウィンドウを閉じると終了します。バックグラウンドで実行するには `nohup` と組み合わせます:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```

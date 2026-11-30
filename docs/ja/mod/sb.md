---
url: /ja/mod/sb.md
---
# x sb

`x sb` は、最小権限でコマンドを実行するクロスプラットフォームのサンドボックスランナーです。

`--net` でネットワークアクセスを有効化、`--tty` で TTY アクセス、`--pwd` でカレントディレクトリへのアクセスを許可するといった、Deno 風の権限制御に対応しています。



macOS では動的に生成したプロファイルを用いて `sandbox-exec` を使います。

Linux では pledge 風の制約を利用します。

サポートされていないシステムでは `___X_CMD_SB_RUN_ANYWAY=1` により実行を強制できます。



フルコンテナを使わずに、スクリプトやツールを軽量で権限制限のある環境で保護するのに最適です。

## 使用例

curl のアクセスをブロックする

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

`./tmp` ディレクトリへの書き込みアクセスを許可します。`touch /tmp/test.txt` コマンドは成功するはずです

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

ホームディレクトリにアクセスします。`ls ~` コマンドは成功するはずです

```sh
x sb --home ls ~
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x sb airrun](/ja/mod/sb/airrun.md) | ネットワークアクセスを禁止する一方で、ローカルリソース（ファイルシステム、TTYなど）へは幅広くアクセスできます |
| [x sb editrun](/ja/mod/sb/editrun.md) | 指定したディレクトリやファイルを変更する操作（ファイルの作成・書き込み・削除など）を許可します |
| [x sb stdiorun](/ja/mod/sb/stdiorun.md) | ファイルシステムの変更とネットワークアクセスを禁止した、強く制限されたサンドボックス環境を提供します |

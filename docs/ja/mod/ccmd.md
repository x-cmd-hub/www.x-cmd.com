---
url: /ja/mod/ccmd.md
---
# x ccmd

コマンド実行結果をキャッシュし、時間のかかるコマンドの再実行を回避します。

キャッシュの有効期限（n[smhdw] 形式）、自動の無効化と更新に対応します。

curl や複雑なクエリなど、処理の遅い操作のキャッシュに最適です。


::: tip **デフォルトの実行方法**: `x ccmd -- <command>` はコマンド出力を直接キャッシュします
**時間単位**: s(秒)、m(分)、h(時)、d(日)、w(週) - デフォルトは 1d

**使用例**: `x ccmd 1h -- curl https://api.example.com/data`



**注意**: exec サブコマンドを使う場合、ccmd の引数と実行するコマンドを区切るため --

が必要です
:::


## 使用例

例: ls コマンドの結果をキャッシュ（デフォルト 1 日）

```sh
x ccmd -- ls -la
```

例: HTTP リクエストを 1 時間キャッシュ

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

例: IP ジオロケーション問い合わせを 30 分キャッシュ

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

例: curl コマンドのキャッシュパスを表示

```sh
x ccmd which curl
```

例: curl コマンドのキャッシュを削除

```sh
x ccmd invalidate curl
```

例: すべてのキャッシュを削除

```sh
x ccmd clear
```

例: カスタムキャッシュディレクトリを使用

```sh
x ccmd setup /tmp/my-cache
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ccmd which](/ja/mod/ccmd/which.md) | 指定コマンドのキャッシュファイルパスを表示 |
| [x ccmd clear](/ja/mod/ccmd/clear.md) | すべてのキャッシュファイルを削除 |
| [x ccmd invalidate](/ja/mod/ccmd/invalidate.md) | 指定コマンドのキャッシュを無効化し、次回実行時に再生成されます |
| [x ccmd setup](/ja/mod/ccmd/setup.md) | カスタムキャッシュディレクトリを設定（デフォルトはシステムの一時ディレクトリ） |
| [x ccmd teardown](/ja/mod/ccmd/teardown.md) | カスタムキャッシュディレクトリ設定をクリーンアップして削除 |
| [x ccmd exec](/ja/mod/ccmd/exec.md) | コマンドを実行して結果をキャッシュ（デフォルトのサブコマンド） |
| [x ccmd v1](/ja/mod/ccmd/v1.md) | v1 API インターフェース（内部用） |
| [x ccmd _x_cmd_advise_json](/ja/mod/ccmd/_x_cmd_advise_json.md) | advise JSON を生成（内部用） |

---
url: /ja/mod/crush.md
---
# x crush

crush は Charm チームが Go で開発した AI アシスタントで、コード分析、LSP 統合、ターミナルからの対話的やり取りを通じて開発者を支援するために設計されています。

コンテキストに応じたコードの提案や解説 insightful な情報を提供するため、ローカル開発ワークフローを効率化iphersする神器となります。

プロジェクト: https://github.com/charmbracelet/crush


::: tip
x gemini と x openai で設定した API キーは、環境変数 OPENAI_API_KEY と GEMINI_API_KEY を通じて crush に渡されます。
:::


## 使用例

対話モードで起動

```sh
x crush
```

デバッグログ付きで起動

```sh
x crush -d
```

指定したディレクトリでデバッグログ付きで起動

```sh
x crush -d -c /path/to/project
```

非対話型のプロンプトを 1 件実行

```sh
x crush run "Explain the use of context in Go"
```

危険モードで実行 (すべての権限を自動承認)

```sh
x crush -y
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x crush init](#x-crush-init) | 対話형プロンプトで crush モジュールの設定を初期化する |
| [x crush cfg](#x-crush-cfg) | crush モジュールの設定ファイルと設定を管理する |
| [x crush cur](#x-crush-cur) | 現在の crush セッションの既定値を管理する |


### x crush init

対話형プロンプトで crush モジュールの設定を初期化する


- **使用方法**:

```sh
x crush init|--init
```

### x crush cfg

crush モジュールの設定ファイルと設定を管理する



::: info
- proxy: API リクエストのネットワークプロキシを設定する
:::


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | セッションのすべての既定値を消去し、設定ファイルの既定値に戻す |
| [x crush cfg cat](#x-crush-cfg-cat) | 現在のセッション既定値をすべて表示する |
| [x crush cfg set](#x-crush-cfg-set) | モジュールが使用する現在の crush セッションの既定値を設定する |


### x crush cfg clear

セッションのすべての既定値を消去し、設定ファイルの既定値に戻す


- **使用方法**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

現在のセッション既定値をすべて表示する


- **使用方法**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

モジュールが使用する現在の crush セッションの既定値を設定する


- **使用方法**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `proxy=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | プロキシを設定する |


### x crush cfg set proxy=

プロキシを設定する


- **使用方法**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

現在の crush セッションの既定値を管理する



::: info
- proxy: API リクエストのネットワークプロキシを設定する
:::


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | モジュールが使用する現在の crush セッションの既定値を設定する |


### x crush cur set

モジュールが使用する現在の crush セッションの既定値を設定する


- **使用方法**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `proxy=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | プロキシを設定する |


### x crush cur set proxy=

プロキシを設定する


- **使用方法**:

```sh
x crush cur|--cur set proxy=
```
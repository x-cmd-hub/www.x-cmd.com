---
url: /ja/mod/gh/anyrun.md
---
# x gh anyrun

GitHub Actions によるサーバーレスなスクリプト実行


::: info 最初の手順（リポジトリごと 1 回）: `x gh anyrun init -r <owner/repo>`
workflow をリポジトリにアップロードします。最初の `run` の前に必ず実行してください。
:::

::: info ローカルスクリプトは拡張子で実行されます: `.sh` → bash、`.py` → python3、`.js`/`.ts` → bun。
インラインコマンドの前には `--` を付けます。`run` は待機して `output.log` を出力します。`wait` は Run ID がある場合にのみ使用します。

workflow テンプレートを更新したら `init` を再実行してください。
:::

::: tip 単発の作业、送信方向のネットワーク確認、ローカルでは実行したくないスクリプトに便利です。
Runner は ubuntu-latest で、bash、python3、bun が使えます。それ以外はスクリプト内でインストールしてください。
:::


## 使用例

例: リポジトリに対して workflow を一度だけセットアップする

```sh
x gh anyrun init -r <owner/repo>
```

例: インラインのシェルコマンドを実行して出力を表示する

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

例: クリーンな Ubuntu runner 上でパイプラインを実行する

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

例: ローカルのシェルスクリプトをアップロードして実行する

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

例: ローカルの Python スクリプトを python3 で実行する

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

例: ローカルの TypeScript ファイルを bun で実行する

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

シナリオ: dev ブランチの workflow を使用して実行する

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

シナリオ: 起動済みの実行を待って出力を表示する

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | リポジトリで anyrun ワークフローを初期化する |
| [x gh anyrun run](#x-gh-anyrun-run) | GitHub Actions でスクリプトを実行する |
| [x gh anyrun wait](#x-gh-anyrun-wait) | workflow の実行完了を待ちます |


### x gh anyrun init

リポジトリで anyrun ワークフローを初期化する



::: info `.github/workflows/x-cmd-gh-anyrun.yml` を対象リポジトリにアップロードします。
各リポジトリで一度だけ実行すれば十分です。x-cmd 側でワークフローテンプレートを更新したら、`init` を再実行してください。
:::


- **使用例**:

例: リポジトリを一度だけセットアップする

```sh
x gh anyrun init -r <owner/repo>
```

例: ワークフローを指定したブランチにアップロードする

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

シナリオ: anyrun ワークフローテンプレートを更新した後に再アップロードする

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **使用方法**:

```sh
x gh anyrun init
```

### x gh anyrun run

GitHub Actions でスクリプトを実行する



::: info 最初の手順（リポジトリごとに 1 回）: `x gh anyrun init -r <owner/repo>`
そのリポジトリで最初に `run` する前に必ず必要です。
:::

::: info ローカルスクリプトは拡張子で実行されます: `.sh` → bash、`.py` → python3、`.js`/`.mjs`/`.cjs`/`.ts` → bun。
インラインコマンドの前には `--` を付けます。`run` は待機して `output.log` を出力します。
:::

::: tip インラインコマンドは runner 上で `inline-command.sh` として保存され、bash で実行されます。
自動待機に失敗した場合は、表示された Run ID を控え、`x gh anyrun wait -r <owner/repo> <run_id>` で待ち続けてください。
:::

::: tip
runner は ubuntu-latest で、bash・python3・bun が付属します。それ以外はスクリプト内でインストールしてください。
:::


- **使用例**:

例: インラインのシェルコマンドを実行する

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

例: 引用符付きスペースを含むインラインコマンド（最後まで保持されます）

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

例: クリーンな Ubuntu runner 上でパイプラインを実行する

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

例: ローカル shell スクリプトをアップロードして実行する

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

例: ローカル Python スクリプトを python3 で実行する

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

例: ローカルの TypeScript ファイルを bun で実行する

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

例: ローカルの ESM JavaScript ファイルを bun で実行する

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

シナリオ: dev ブランチのワークフローを使用する（そのブランチで init 済みの場合）

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **使用方法**:

```sh
x gh anyrun run <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | インラインコマンドまたはローカルスクリプトのパス。オプションとコマンドを区切るには `--` を使います |


### x gh anyrun wait

workflow の実行完了を待ちます



::: info 実行ステータスを 10 秒ごとにポーリングして完了を待ち、完了後に `x-cmd-gh-anyrun-output` をダウンロードして
`output.log` を出力します。`run` はすでに自動待機するため、切り離して起動した run に `wait` を使ってください。
:::


- **使用例**:

例: 実行を待って出力を表示する

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

シナリオ: anyrun の実行一覧から Run ID を調べる

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **使用方法**:

```sh
x gh anyrun wait <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID（`x gh anyrun run` が出力します。`x gh action run ll` でも取得できます） |

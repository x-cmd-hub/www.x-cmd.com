---
url: /ja/mod/skill/add.md
---
# x skill add

現在のプロジェクトに skill を追加（デフォルトで .agents/skills/ と .claude/skills/ の両方にインストール）


::: tip デフォルトでは .agents/skills/ と .claude/skills/ の両方にインストールされます。
特定のエージェントのディレクトリに限定するには --agent を使用します。
:::

::: tip clawhub/ 接頭辞の skill を追加すると、システムはネットワーク環境に応じてデータソースを自動的に選択します。
中国のユーザーはアクセシビリティ向上のため ByteDance/Volcano Engine ミラー (cn.clawhub-mirror.com) を使用します。

 中国以外のユーザーは OpenCLAW 公式プラットフォーム (clawhub.ai) を使用します。

参照: https://cn.clawhub-mirror.com/about または https://clawhub.ai/about
:::


## 使用例

例: pptx skill を追加（デフォルトで .agents/skills/ と .claude/skills/ の両方にインストール）

```sh
x skill add anthropics/pptx
```

例: claude-code agent のみに pptx skill を追加

```sh
x skill add anthropics/pptx --agent claude
```

例: Clawhub から self-improving-agent skill を追加

```sh
x skill add clawhub/self-improving-agent
```

例: GitHub リポジトリから複数の skill を追加

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

例: GitHub から skill を追加（キャッシュをスキップ）

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## 使用方法

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill のソース（skills または GitHub URL） |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--skill-dir` |  | skill のディレクトリを指定 |
| `--agent`, `-a` |  | AI エージェントの種類を指定（そのエージェントのディレクトリにのみインストール） |
| `--skill`, `-s` |  | 追加する skill 名を指定 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--project`, `-p` | プロジェクトスコープにインストール |
| `--global`, `-g` | グローバルスコープにインストール |
| `--no-cache` | キャッシュをスキップして再ダウンロード |

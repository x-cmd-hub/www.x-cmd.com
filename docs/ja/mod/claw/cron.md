---
url: /ja/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

定期タスク管理（x cron のラッパー）


::: tip 'x claw cron' は 'x cron' のラッパーです。
'add' 以外のサブコマンドはすべてそのまま渡されます。

'add' は基本的な検証を行い、コマンドが 'x claw agentrequest' で始まらない場合に警告します。

名前空間は内部で管理されています。上書きしようとしたりしないでください。
:::

::: tip
最初のタスクを追加する前に、ユーザーのタイムゾーンを確認し、必要に応じて tz サブコマンドを使ってください。
:::


## 使用例

例: 毎日 9 時に WeChat で朝報を送る（メッセージに Goal/Tools/Steps/Output/Delivery を含む）

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

例: タイムゾーンを UTC+8 (CST-8) に設定する

```sh
x claw cron tz CST-8
```

例: 毎日 2 時に Agent が生成したバックアップスクリプトを実行する

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

例: 毎日 8 時に広州市白云区の天气预报を送信する

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

例: morning-report タスクを削除する

```sh
x claw cron rm --name "morning-report"
```

例: すべてのスケジュールタスクを一覧表示する

```sh
x claw cron ls
```

例: 式が現在時刻に一致するかをテストする

```sh
x claw cron match "0 9 * * *"
```

例: morning-report タスクをすぐに実行する

```sh
x claw cron exec --name "morning-report"
```

例: タイムゾーンを Asia/Shanghai に設定する

```sh
x claw cron tz Asia/Shanghai
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | スケジュールタスクを追加します。2 番目の引数は実行可能なコマンド文字列である必要があります。 |
| [x claw cron rm](#x-claw-cron-rm) | スケジュールタスクを削除する |
| [x claw cron ls](#x-claw-cron-ls) | すべてのタスクを一覧表示する |
| [x claw cron match](#x-claw-cron-match) | 指定した時刻が cron 式に一致するかをテストする |
| [x claw cron run](#x-claw-cron-run) | cron デーモンをフォアグラウンドで実行する |
| [x claw cron exec](#x-claw-cron-exec) | タスクのコマンドを直接実行する（スケジュールを無視、テスト用） |
| [x claw cron tz](#x-claw-cron-tz) | タイムゾーンを設定または表示する |
| [x claw cron history](#x-claw-cron-history) | タスクの実行詳細を表示する（タイムスタンプを省略すると直近の実行を表示） |


### x claw cron add

スケジュールタスクを追加します。2 番目の引数は実行可能なコマンド文字列である必要があります。



::: tip 2 番目の引数（コマンド）は、対話的な TTY コマンドではなく、実行可能な文字列でなければなりません。
ユーザーへの通知や AI エージェントの起動には 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;'' を使います。

&lt;msg&gt; は記憶が一切ない新しいエージェントに渡るため、Goal、Tools、Steps、Output、Delivery を必ず含めてください。

独立したタスク（エージェント/メッセージ不要）の場合は、'bash /path/to/agent-generated-backup.sh' のような任意の実行可能コマンドを使います。
:::

::: tip
最初のタスクを追加する前に、ユーザーのタイムゾーンを確認し、必要に応じて tz サブコマンドを使ってください。
:::


- **使用例**:

例: 毎日 9 時に WeChat で朝報を送る（メッセージに Goal/Tools/Steps/Output/Delivery を含む）

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

例: 毎日 2 時に Agent が生成したバックアップスクリプトを実行する

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

例: 毎日 8 時に広州市白云区の天气预报を送信する

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **使用方法**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | cron 式（例: '0 9 * * *'） |
| `#2` | 実行するコマンド。通常は 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"'
として AI エージェントを起動し、ユーザーに通知します。エージェント/メッセージが不要でも、実行可能なコマンド（対話式でないもの）である必要があります。
 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--name` | タスク名（一意である必要があります） |
| `--desc` | タスクの説明 |
| `--once` | 一度だけ実行し、実行後に自動削除する |


### x claw cron rm

スケジュールタスクを削除する


- **使用例**:

例: morning-report タスクを削除する

```sh
x claw cron rm --name "morning-report"
```

- **使用方法**:

```sh
x claw cron rm [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--name` | タスク名 |


### x claw cron ls

すべてのタスクを一覧表示する


- **使用例**:

例: すべてのスケジュールタスクを一覧表示する

```sh
x claw cron ls
```

- **使用方法**:

```sh
x claw cron ls
```

### x claw cron match

指定した時刻が cron 式に一致するかをテストする


- **使用例**:

例: 式が現在時刻に一致するかをテストする

```sh
x claw cron match "0 9 * * *"
```

- **使用方法**:

```sh
x claw cron match
```

### x claw cron run

cron デーモンをフォアグラウンドで実行する


- **使用例**:

例: cron デーモンをフォアグラウンドで起動する

```sh
x claw cron run
```

- **使用方法**:

```sh
x claw cron run
```

### x claw cron exec

タスクのコマンドを直接実行する（スケジュールを無視、テスト用）


- **使用例**:

例: morning-report タスクをすぐに実行する

```sh
x claw cron exec --name "morning-report"
```

- **使用方法**:

```sh
x claw cron exec [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--name` | タスク名 |


### x claw cron tz

タイムゾーンを設定または表示する


- **使用例**:

例: タイムゾーンを Asia/Shanghai に設定する

```sh
x claw cron tz Asia/Shanghai
```

- **使用方法**:

```sh
x claw cron tz
```

### x claw cron history

タスクの実行詳細を表示する（タイムスタンプを省略すると直近の実行を表示）


- **使用例**:

例: morning-report タスクの直近の実行詳細を表示する

```sh
x claw cron history morning-report
```

例: 指定したタイムスタンプにおける morning-report の実行詳細を表示する

```sh
x claw cron history morning-report 1752300000
```

- **使用方法**:

```sh
x claw cron history <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タスク名 |
| `#2` | 実行のタイムスタンプ（unix エポック）。省略すると直近の実行を表示します |

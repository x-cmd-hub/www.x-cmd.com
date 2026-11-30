---
url: /ko/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

예약 작업 관리(x cron 래퍼)


::: tip 'x claw cron' 은(는) 'x cron' 을(를) 감싸는 래퍼입니다.
'add' 를 제외한 모든 하위 명령은 그대로 전달됩니다.

'add' 는 기본 검증을 수행하며 명령이 'x claw agentrequest' 로 시작하지 않으면 경고합니다.

네임스페이스는 내부적으로 관리되므로 덮어쓰지 마세요.
:::

::: tip
첫 태스크를 추가하기 전에 사용자의 시간대를 확인하고 필요하면 tz 하위 명령을 사용하세요.
:::


## 예시

예: 매일 오전 9시에 WeChat 로 아침 보고서를 보낸다(메시지에 Goal/Tools/Steps/Output/Delivery 포함)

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

예: 시간대를 UTC+8 (CST-8) 로 설정

```sh
x claw cron tz CST-8
```

예: 매일 새벽 2시에 Agent 가 생성한 백업 스크립트를 실행한다

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

예: 매일 오전 8시에 광저우바이윈 구 날씨 예보를 보낸다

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

예: morning-report 태스크 삭제

```sh
x claw cron rm --name "morning-report"
```

예: 예약된 모든 태스크 나열

```sh
x claw cron ls
```

예: 표현식이 현재 시각과 일치하는지 테스트

```sh
x claw cron match "0 9 * * *"
```

예: morning-report 태스크를 즉시 실행

```sh
x claw cron exec --name "morning-report"
```

예: 시간대를 Asia/Shanghai 로 설정

```sh
x claw cron tz Asia/Shanghai
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | 예약된 작업을 추가합니다. 두 번째 인수는 실행 가능한 명령 문자열이어야 합니다. |
| [x claw cron rm](#x-claw-cron-rm) | 예약된 작업 삭제 |
| [x claw cron ls](#x-claw-cron-ls) | 모든 태스크 나열 |
| [x claw cron match](#x-claw-cron-match) | 주어진 시각이 cron 표현식과 일치하는지 테스트 |
| [x claw cron run](#x-claw-cron-run) | cron 데몬을 포그라운드로 실행 |
| [x claw cron exec](#x-claw-cron-exec) | 태스크의 명령을 직접 실행한다(일정 무시, 테스트용) |
| [x claw cron tz](#x-claw-cron-tz) | 시간대 설정 또는 보기 |
| [x claw cron history](#x-claw-cron-history) | 작업 실행 세부 정보를 본다(타임스탬프를 생략하면 최근 실행을 표시) |


### x claw cron add

예약된 작업을 추가합니다. 두 번째 인수는 실행 가능한 명령 문자열이어야 합니다.



::: tip 두 번째 인수(명령)는 대화형 TTY 명령이 아니라 실행 가능한 문자열이어야 합니다.
사용자에게 알리거나 AI 에이전트를 시작하려면 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;'' 을(를) 사용하세요.

&lt;msg&gt; 는 기억이 전혀 없는 새 에이전트에게 전달되므로 Goal, Tools, Steps, Output, Delivery 를 반드시 포함해야 합니다.

독립 작업(에이전트/메시지 불필요)의 경우 'bash /path/to/agent-generated-backup.sh' 같은 임의의 실행 가능한 명령을 사용하세요.
:::

::: tip
첫 태스크를 추가하기 전에 사용자의 시간대를 확인하고 필요하면 tz 하위 명령을 사용하세요.
:::


- **예시**:

예: 매일 오전 9시에 WeChat 로 아침 보고서를 보낸다(메시지에 Goal/Tools/Steps/Output/Delivery 포함)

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

예: 매일 새벽 2시에 Agent 가 생성한 백업 스크립트를 실행한다

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

예: 매일 오전 8시에 광저우바이윈 구 날씨 예보를 보낸다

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

- **사용법**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | cron 표현식(예: '0 9 * * *') |
| `#2` | 실행할 명령입니다. 보통 AI 에이전트를 시작하고 사용자에게 알리기 위해
'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"' 를 사용합니다. 에이전트/메시지가 필요 없어도 실행 가능한 명령(대화형이 아님)이어야 합니다.
 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--name` | 작업 이름(고유해야 함) |
| `--desc` | 작업 설명 |
| `--once` | 한 번 실행하고 실행 후 자동 삭제 |


### x claw cron rm

예약된 작업 삭제


- **예시**:

예: morning-report 태스크 삭제

```sh
x claw cron rm --name "morning-report"
```

- **사용법**:

```sh
x claw cron rm [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--name` | 작업 이름 |


### x claw cron ls

모든 태스크 나열


- **예시**:

예: 예약된 모든 태스크 나열

```sh
x claw cron ls
```

- **사용법**:

```sh
x claw cron ls
```

### x claw cron match

주어진 시각이 cron 표현식과 일치하는지 테스트


- **예시**:

예: 표현식이 현재 시각과 일치하는지 테스트

```sh
x claw cron match "0 9 * * *"
```

- **사용법**:

```sh
x claw cron match
```

### x claw cron run

cron 데몬을 포그라운드로 실행


- **예시**:

예: cron 데몬을 포그라운드로 시작

```sh
x claw cron run
```

- **사용법**:

```sh
x claw cron run
```

### x claw cron exec

태스크의 명령을 직접 실행한다(일정 무시, 테스트용)


- **예시**:

예: morning-report 태스크를 즉시 실행

```sh
x claw cron exec --name "morning-report"
```

- **사용법**:

```sh
x claw cron exec [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--name` | 작업 이름 |


### x claw cron tz

시간대 설정 또는 보기


- **예시**:

예: 시간대를 Asia/Shanghai 로 설정

```sh
x claw cron tz Asia/Shanghai
```

- **사용법**:

```sh
x claw cron tz
```

### x claw cron history

작업 실행 세부 정보를 본다(타임스탬프를 생략하면 최근 실행을 표시)


- **예시**:

예: morning-report 태스크의 최근 실행 세부 정보 보기

```sh
x claw cron history morning-report
```

예: 지정한 타임스탬프의 morning-report 실행 세부 정보 보기

```sh
x claw cron history morning-report 1752300000
```

- **사용법**:

```sh
x claw cron history <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 작업 이름 |
| `#2` | 실행 타임스탬프(unix epoch), 생략하면 최근 실행을 표시 |

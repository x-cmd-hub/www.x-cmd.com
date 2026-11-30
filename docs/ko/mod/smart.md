---
url: /ko/mod/smart.md
---
# x smart

smartctl은 디스크를 제어하고 모니터링하는 도구로, SMART(자체 모니터링, 분석 및 보고 기술) 데이터를 포함한 디스크 상태를 확인하는 데 사용됩니다.

이 모듈은 smartctl 도구를 설치하지 않고도 빠르게 사용할 수 있도록 도와주고, 로컬 디스크 장치를 대화형으로 나열하여 확인할 디스크를 쉽게 선택할 수 있게 합니다.


::: tip smartctl 명령은 디스크의 SMART 데이터에 접근하기 위해 root 권한으로 실행해야 합니다.
Linux 사용자인 경우 sudo 접두사를 추가하지 않아도 sudo 모듈이 자동으로 호출되어 명령을 실행합니다
:::


## 예시

사용 가능한 모든 디스크 경로 나열

```sh
x smart --ls
```

대화형 UI를 열어 디스크를 선택하고 모든 SMART 정보를 표시

```sh
x smart
```

macOS에서 디스크 /dev/disk0의 모든 SMART 정보를 표시합니다

```sh
x smart -a /dev/disk0
```

디스크의 SMART 정보를 바탕으로 Gemini로 보고서를 생성

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

디스크의 SMART 정보를 논의하기 위해 대화형 Gemini 세션을 엽니다

```sh
x smart -a /dev/disk0 | @gemini
```

smartmontools.com 웹사이트에서 "disk health" 관련 콘텐츠를 검색하고 결과를 대화형 테이블 형식으로 표시

```sh
x smart : disk health
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x smart --app](/ko/mod/smart/--app.md) | 디스크의 모든 SMART 정보를 대화형으로 표시 |
| [x smart --ls](/ko/mod/smart/--ls.md) | 사용 가능한 디스크 경로 나열 |
| [x smart ddgo](/ko/mod/smart/ddgo.md) | DuckDuckGo를 사용하여 smartmontools.com 웹사이트에서 관련 정보를 검색 |

---
url: /ko/mod/jq.md
---
# x jq

jq는 2012년 Stephen Dolan이 개발한 가벼운 JSON 처리 도구입니다.

`x jq`는 jq 명령을 기반으로 하며 jq 사용 경험을 향상하기 위해 설계된 강화 모듈입니다. 구체적인 강화 사항은 다음과 같습니다:
1. jq 명령 설치 단순화: 현재 환경에서 jq를 찾을 수 없는 경우, `x jq`는 사용자 환경에 영향을 주지 않는 방식으로 x-cmd 패키지 시스템을 통해 jq를 다운로드하여 설치합니다.
2. `repl` 명령 제공: fzf를 사용하여 JSON 데이터를 대화형으로 읽고 탐색할 수 있는 방법을 제공합니다.

## 예시

예: JSON 파일에서 name 필드 추출

```sh
x jq '.name' data.json
```

예: JSON 배열의 각 요소를 순회

```sh
x jq '.items[]' data.json
```

예: x ascii 출력을 처리하기 위해 대화형 모드 활성화

```sh
x ascii --json | x jq r
```

예: test.json을 처리하기 위해 대화형 모드 활성화

```sh
x jq r test.json
```

예: 새 JSON 객체 만들기

```sh
x jq -n '{"key":"value"}'
```

예: 18세 초과 사용자 필터링

```sh
x jq '.[] | select(.age > 18)' users.json
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x jq open](/ko/mod/jq/open.md) | 브라우저에서 jqplay.org 사이트를 여세요. |
| [x jq repl](/ko/mod/jq/repl.md) | 대화형 JSON 뷰어를 사용해 JSON 데이터 읽기 및 탐색 |
| [x jq --cmd](/ko/mod/jq/--cmd.md) | jq 명령을 직접 실행 |

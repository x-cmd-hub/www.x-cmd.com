---
url: /ko/mod/gh/run.md
---
# x gh run

`x gh action run` 의 축약 별칭

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh run ls](#x-gh-run-ls) | 대화형 UI로 워크플로 실행 정보를 표시 |
| [x gh run ll](#x-gh-run-ll) | 저장소의 워크플로 실행 정보를 나열합니다 |
| [x gh run info](#x-gh-run-info) | 워크플로 실행 정보 가져오기 |
| [x gh run view](#x-gh-run-view) | 워크플로 실행의 작업 요약을 나열 |
| [x gh run cancel](#x-gh-run-cancel) | 워크플로 실행을 취소합니다 |
| [x gh run rerun](#x-gh-run-rerun) | 워크플로 실행 다시 실행 |
| [x gh run browse](#x-gh-run-browse) | 브라우저에서 워크플로 실행 열기 |
| [x gh run log](#x-gh-run-log) | 워크플로 실행 로그 보기 |


### x gh run ls

대화형 UI로 워크플로 실행 정보를 표시


- **예시**:

x-cmd/xx 저장소의 워크플로를 표시하는 대화형 테이블

```sh
x gh action run ls -r x-cmd/xx
```

- **사용법**:

```sh
x gh run ls
```

### x gh run ll

저장소의 워크플로 실행 정보를 나열합니다


- **예시**:

터미널 테이블로 x-cmd/xx 저장소의 워크플로 표시

```sh
x gh action run ll -r x-cmd/xx
```

- **사용법**:

```sh
x gh run ll
```

### x gh run info

워크플로 실행 정보 가져오기


- **예시**:

x-cmd/xx 저장소에서 실행 ID 9458657731의 워크플로 실행 정보를 표시

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **사용법**:

```sh
x gh run info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh action run ls` 로 확인) |


### x gh run view

워크플로 실행의 작업 요약을 나열


- **예시**:

x-cmd/xx 저장소에서 ID 9458657731인 워크플로 실행의 작업 정보를 표시

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **사용법**:

```sh
x gh run view|v <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh action run ls` 로 확인) |


### x gh run cancel

워크플로 실행을 취소합니다


- **예시**:

x-cmd/xx 저장소에서 ID 9458657731인 워크플로 실행의 작업 정보를 취소합니다

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **사용법**:

```sh
x gh run cancel <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh action run ls` 로 확인) |


### x gh run rerun

워크플로 실행 다시 실행


- **예시**:

x-cmd/xx 저장소에서 ID 9458657731인 워크플로 실행의 작업 정보를 다시 실행합니다

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **사용법**:

```sh
x gh run rerun <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh action run ls` 로 확인) |


### x gh run browse

브라우저에서 워크플로 실행 열기


- **예시**:

웹 브라우저에서 `x-cmd/xx` 저장소의 ID `9458657731`인 워크플로 실행의 작업 정보를 엽니다.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **사용법**:

```sh
x gh run browse|b <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh action run ls` 로 확인) |


### x gh run log

워크플로 실행 로그 보기


- **예시**:

x-cmd/xx 저장소에서 ID 9458657731인 워크플로 실행의 실행 로그를 봅니다.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **사용법**:

```sh
x gh run log <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh action run ls` 로 확인) |

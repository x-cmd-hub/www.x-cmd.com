---
url: /ko/mod/worker/info.md
---
# x worker info

워커 상세 정보 표시


::: tip
출력에는 PID, 시작 시간, 상태(ongoing/done)가 포함됩니다. 워커가 아직 실행 중인지 스크립트에서 확인하기 좋습니다
:::


## 사용법

```sh
x worker info [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--ns` |  | 네임스페이스 지정 |
| `--name` |  | 워커 이름 지정 |

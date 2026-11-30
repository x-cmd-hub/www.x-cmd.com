---
url: /ko/mod/tping.md
---
# x tping

이 모듈은 TCP 프로토콜을 사용하고 curl을 이용해 로컬 컴퓨터에서 대상 호스트와 포트로의 단순한 평문 TCP 연결을 설정합니다.


::: tip v8.4 이전 버전의 curl과 Windows의 curl.exe는 대상 호스트에서 데이터를 가져올 때 TCP 연결을 수동으로 끊어야 하는 문제를 해결하기 위해,
'x cosmo curl'을 사용하여 cosmo의 curl 바이너리를 호출하세요.

cosmo에 대한 정보는 'x cosmo -h'로 확인하세요
:::


## 예시

기본 모드(상세 모드, 포트 80)로 ping 결과를 출력

```sh
x tping bing.com
```

ping 결과를 히트맵으로 표시

```sh
x tping --heatmap bing.com
```

ping 결과를 막대그래프 모드로 표시

```sh
x tping --bar bing.com:80
```

10번 ping한 뒤 중지 (ping 횟수 제한)

```sh
x tping -n 10 bing.com
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tping run](/ko/mod/tping/run.md) | TCP 연결 전송 |

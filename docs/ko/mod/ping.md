---
url: /ko/mod/ping.md
---
# x ping

호스트에 도달할 수 있는지 확인하는 ping 네트워크 연결성 테스트 도구.

히트맵, 막대 그래프 등 다양한 시각화 출력 모드를 지원합니다.

## 예시

예: 기본값으로 ping bing.com 수행

```sh
x ping
```

예: ping bing.com

```sh
x ping bing.com
```

예: 8.8.8.8 로 ping 패킷 4개 전송

```sh
x ping -c 4 8.8.8.8
```

예: ping 결과를 히트맵으로 표시

```sh
x ping --heatmap 8.8.8.8
```

예: ping 결과를 막대 그래프로 표시

```sh
x ping --bar bing.com
```

예: ping 출력을 처리하고 히트맵으로 표시

```sh
ping bing.com | x ping vis --heatmap
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ping --run](/ko/mod/ping/--run.md) | ping 명령을 실행하고 결과를 그래프로 표시 |
| [x ping vis](/ko/mod/ping/vis.md) | 입력된 ping 명령의 결과를 시각화 |
| [x ping --](/ko/mod/ping/--.md) | ping 명령을 직접 실행 |

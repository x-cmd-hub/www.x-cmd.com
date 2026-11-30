---
url: /ko/mod/ascii.md
---
# x ascii

ascii 모듈은 ASCII 코드표 조회, 문자·이미지·예술적 불꽃을 ASCII 아트로 표시하는 등 ASCII 관련 작업을 처리하기 위한 모듈입니다.

table 하위 명령이 shell/awk로 구현된 점을 제외한 나머지 명령은 pkg 또는 npm을 사용해 필요할 때 다운로드하고 실행합니다. 예를 들어 cfont와 map은 npm에 호스팅된 모듈을 사용하며 deno를 통해 최소 권한으로 필요할 때 다운로드하고 실행합니다.

## 예시

예시: ASCII 코드표 보기

```sh
x ascii table
```

예시: 소문자의 ASCII 코드 보기

```sh
x ascii table lower
```

예시: Ctrl-A의 ASCII 코드 보기

```sh
x ascii table ^A
```

예시: 16진수 0x41에 해당하는 문자 보기

```sh
x ascii table 0x41
```

예시: 'x-cmd'를 ASCII 아트로 변환

```sh
x ascii cfont x-cmd
```

예시: 빨강-파랑 그라데이션 ASCII 아트 만들기

```sh
x ascii cfont x-cmd -g red,blue
```

예시: 빨간 배경으로 텍스트 가운데 맞춤

```sh
x ascii cfont x-cmd -a center -b red
```

예시: ASCII 불꽃 애니메이션 demo 1 표시

```sh
x ascii firework -d 1
```

예시: 1-10에 대한 ASCII 꺾은선 그래프 그리기

```sh
seq 1 10 | x ascii graph
```

예시: 터미널에 ASCII 세계 지도 표시

```sh
x ascii map
```

예시: 이미지를 ASCII 아트로 변환

```sh
x ascii imagec photo.jpg
```

예시: 터미널에서 Mermaid 다이어그램 렌더링

```sh
x ascii mermaid
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ascii table](/ko/mod/ascii/table.md) | ASCII 코드표 조회 |
| [x ascii cfonts](/ko/mod/ascii/cfonts.md) | 문자열을 ASCII 아트로 변환 |
| [x ascii imagec](/ko/mod/ascii/imagec.md) | ascii-image-converter를 사용해 이미지를 ASCII 아트로 변환 |
| [x ascii map](/ko/mod/ascii/map.md) | 세계 지도 살펴보기 |
| [x ascii graph](/ko/mod/ascii/graph.md) | ASCII 꺾은선 그래프 그리기 |
| [x ascii mermaid](/ko/mod/ascii/mermaid.md) | 터미널에서 Mermaid 그래프 렌더링 |
| [x ascii firework](/ko/mod/ascii/firework.md) | firework-rs를 다운로드해 실행하여 ASCII 아트 불꽃을 시뮬레이션합니다 (esc 키를 눌러 프로그램 종료) |

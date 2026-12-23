---
url: /ko/mod/colr.md
---
# x colr

컬러 파인더는 ANSI 컬러와 그에 대응하는 컬러 코드를 찾는 도구입니다. 256색과 RGB 컬러 시스템을 모두 지원합니다.

## 예시

256색 팔레트의 모든 색상 코드와 대응하는 유사 색상을 나열합니다

```sh
x colr
```

8색을 색상 코드로 표시한 차트

```sh
x colr 8
```

green과 유사한 색상을 찾습니다

```sh
x colr ls green
```

red의 유사 색상을 표시합니다

```sh
x colr --red
```

rgb(0,128,0)과 유사한 색상을 찾습니다

```sh
x colr 0,128,0
```

#008000과 유사한 색상을 찾습니다

```sh
x colr #008000
```

최소 RGB 값 100, 최대 RGB 값 200, 색상 범위 간격 50으로 무지개 색상을 출력합니다

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x colr 8](/ko/mod/colr/8.md) | 8색을 색상 코드로 표시한 차트 |
| [x colr 256](/ko/mod/colr/256.md) | 256색을 색상 코드로 표시한 표 |
| [x colr fz](/ko/mod/colr/fz.md) | 256색 팔레트의 모든 색상 코드와 대응하는 유사 색상을 나열합니다 |
| [x colr ls](/ko/mod/colr/ls.md) | 지정한 8색 또는 256색과 유사한 색상을 찾습니다 |
| [x colr rgb](/ko/mod/colr/rgb.md) | 지정한 RGB 색상과 유사한 색상을 찾습니다 |
| [x colr rainbow](/ko/mod/colr/rainbow.md) | 무지개 색상으로 표시한 출력 내용 |

---
url: /ko/mod/gm.md
---
# x gm

GraphicsMagick는 ImageMagick와 유사한 강력한 이미지 처리 도구입니다.

이 모듈은 주로 graphicsmagick가 없는 환경에서 pixi를 이용해 graphicsmagick를 빠르게 설치하고 사용할 수 있도록 돕기 위해 만들어졌습니다.

pixi에 대한 정보는 https://prefix.dev/ 를 방문하거나 'x pixi --help' 를 실행하세요.

## 예시

jpg 형식 이미지를 png 형식으로 변환하기

```sh
x gm convert test.jpg test.png
```

새로운 너비로 이미지 크기 조정하기

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

convert가 지원하는 이미지 형식 보기

```sh
x gm convert -list formats
```

`gm -help` 명령과 동일

```sh
x gm -- -help
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gm --](/ko/mod/gm/--.md) | 'gm' 명령을 직접 실행하기 |

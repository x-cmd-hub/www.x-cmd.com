---
url: /ko/mod/emoji.md
---
# x emoji

이모티콘 나열

## 예시

예: 대화형 앱에서 모든 이모티콘 보기

```sh
x emoji
```

예: 모든 이모티콘 나열

```sh
x emoji ls
```

예: smileys/face-smiling 그룹의 이모티콘 나열

```sh
x emoji ls smileys face-smiling
```

예: smileys 그룹의 이모티콘을 CSV 형식으로 나열

```sh
x emoji ls smileys --csv
```

예: 이모티콘을 표 형식으로 나열

```sh
x emoji ls --table
```

예: 모든 이모티콘 그룹 나열

```sh
x emoji ls --group
```

예: 로컬 이모티콘 리소스 패키지 업데이트

```sh
x emoji update
```

예: 이모티콘 리소스 캐시 경로 보기

```sh
x emoji which
```
## 소개



emoji 모듈은 에모지 표현을 보여주는 데 쓰입니다.


1. TUI 앱에서 에모지 표시:
  - 사용자는 터미널에서 에모지 키워드를 대화형으로 검색해 원하는 에모지를 찾을 수 있습니다.
  - 또는 단축키 `f`로 카테고리 안에서 에모지 종류별로 걸러낼 수 있습니다.
2. 카테고리별로 에모지 표시: 사용자는 `--group` 파라미터로 모든 에모지를 묶어서 볼 수 있습니다.



## theme 기능과 함께 사용하기



theme의 emoji 기능을 쓰면 theme 프롬프트에 재미있는 에모지를 더할 수 있습니다. 예를 들어:
```
# 예를 들어 축구를 추가합니다
x theme feature use emoji "⚽️ "
```

자세한 내용은 [theme의 emoji 소개](/ko/theme/emoji.md)를 참고하세요.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x emoji ls](/ko/mod/emoji/ls.md) | 이모티콘 표시 |
| [x emoji update](/ko/mod/emoji/update.md) | 로컬 이모티콘 리소스 패키지 업데이트 |
| [x emoji which](/ko/mod/emoji/which.md) | 이모티콘 리소스 팩의 캐시 경로 확인 |

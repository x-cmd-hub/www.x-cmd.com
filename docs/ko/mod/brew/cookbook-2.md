---
url: /ko/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Homebrew 다운로드 통계와 개인정보 설정

## Homebrew 공식 소프트웨어 다운로드 통계 확인하기

`x brew` 는 Homebrew 코어 패키지와 cask 소프트웨어의 다운로드 및 설치 데이터를 조회할 수 있습니다.

```sh
x brew analytics data
```

![x brew analytics data](/ko/image/mod/brew.2_1.webp)

출력 형식과 조회할 일수를 지정할 수도 있습니다. 예를 들어 최근 30 일 동안 가장 많이 다운로드된 Homebrew cask 소프트웨어 상위 10개를 CSV 형식으로 출력하려면 다음과 같이 실행합니다.

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Homebrew 분석 추적 끄기

Homebrew 은 기본적으로 소프트웨어 설치, 삭제, 업데이트 같은 이용 데이터를 수집해 소프트웨어 설치와 사용자 경험을 최적화합니다.

이 점이 마음에 걸린다면 다음 명령으로 끌 수 있습니다.

```sh
x brew analytics off
```


---
[더 보기] brew 모듈에 대해 더 알고 싶다면 x-cmd 웹사이트 - x-cmd.com/mod/brew 를 방문해 보세요


---
url: /ko/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - 터미널 경험 개선하기

## 명령줄 프롬프트에 이모지 추가하기

`x theme` 모듈은 사용자가 명령줄 프롬프트에 다양한 `emojis` 를 추가할 수 있게 해, 터미널을 더 개인화되고 재미있게 만듭니다.

예를 들어 현재 세션의 명령줄 프롬프트에 엄지 척(👍) 이모지를 넣거나, 중산의 오늘 날씨를 표시해 볼 수 있습니다:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/ko/image/mod/theme.2_1.webp)

특정 `emojis` 를 전역 환경의 명령줄 프롬프트에 추가하고 싶다면 다음과 비슷한 명령어를 쓰면 됩니다:

```sh
x theme feature use emoji 👍
```

## 명령줄 프롬프트의 기호 조정하기

`x theme` 모듈은 명령줄 프롬프트의 기호를 바꾸는 기능을 제공합니다. 특정 문화나 기호에 관심이 있고 프롬프트에 문화별 기호를 표시하고 싶다면 다음 명령어를 시도해 보세요.

예를 들어 현재 세션의 명령줄 프롬프트 기호를 도교 문화의 문자로, 또는 이집트 문화의 문자로 바꿔 보는 예입니다:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/ko/image/mod/theme.2_2.webp)

## transient 기능 사용하기

터미널을 쓸 때 현재 작업에 더 집중하고 불필요한 정보에 방해받지 않도록, `x theme` 모듈은 강력한 기능인 `transient` 도 함께 제공합니다.

transient 기능을 켜면 명령어가 실행될 때마다 이전 명령줄 프롬프트 내용이 자동으로 지워져, 관련 없는 정보의 표시가 줄어듭니다.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/ko/image/mod/theme.2_3.webp)

---
[More] theme 모듈에 대해 더 알고 싶다면 x-cmd 공식 웹사이트 - x-cmd.com/mod/theme 를 방문해 보세요

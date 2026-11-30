---
url: /ko/mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - 터미널을 보기 좋게 꾸미기

## 인터랙티브 터미널 테마 미리보기

`x theme` 모듈은 명령줄 프롬프트의 표시 스타일과 `x-cmd` 인터랙티브 컴포넌트의 색상 테마를 바꿔, 터미널을 눈으로 보기 좋고 개인화되게 만듭니다.

다음 명령어만 실행하면 인터랙티브 APP 이 열려, 여러 터미널 테마를 직관적으로 둘러보고 미리 볼 수 있습니다:

```sh
x theme
```

![x theme](/ko/image/mod/theme.1_1.webp)

- 인터랙티브 APP 에서는 테마를 편하게 골라 조정할 수 있습니다:
    - **위쪽 영역**에는 테마 목록이 표시됩니다:
        - **가장 왼쪽**은 `cvus`, `scv` 같은 테마 분류입니다;
        - **가운데**는 `el`(간결 스타일), `dracula`(다크 스타일) 같은 서로 다른 컴포넌트 조합 방식입니다;
        - **가장 오른쪽**은 `blue-1`, `orange-2` 같은 색상 테마입니다.
    - **아래쪽 영역**에는 현재 선택한 테마의 실시간 미리보기가 표시되어, 적용 전에 미리 체험해 볼 수 있습니다.

## 현재 사용 중인 테마 보기

테마 이름은 `<component_scheme/color_scheme>` 형식을 따릅니다. 예를 들어 `el/1`, `el/blue-2` 같은 식입니다.

`el` 은 컴포넌트 조합 방식을, `blue` 는 파란색을 주색상으로 삼는다는 뜻이고, `1` 은 밝은 색, `2` 는 어두운 색을 뜻합니다.

```sh
x theme current
```

![x theme current](/ko/image/mod/theme.1_2.webp)

## 테마 설정하기

`x theme` 모듈에는 `120+` 개의 내장 테마가 있습니다. `x theme ls -a` 명령어로 쓸 수 있는 모든 테마를 빠르게 볼 수 있습니다.

터미널 테마를 바꾸고 싶다면 `x theme use` 명령어로 전역 환경에 새 테마를 적용하면 됩니다:

::::ul
::: li 테마 `el` 적용하기

```sh
x theme use el
```

:::

::: li 테마 `dracula/orange-1` 적용하기

```sh
x theme use dracula/orange-1
```

:::

::: li 무작위 테마 모드

```sh
x theme use random
```

:::
::::

![x theme use random](/ko/image/mod/theme.1_3.webp)

::: tip
위에서 언급한 `random` 은 무작위 테마 모드로, 새 shell 세션을 열 때마다 다른 테마를 자동으로 골라 터미널 화면을 늘 새로워 보이게 합니다. (이스터 에그 테마라고 생각하시면 됩니다~)
:::

---
[More] theme 모듈에 대한 자세한 내용은 x-cmd 공식 웹사이트 - x-cmd.com/mod/theme 에서 확인하세요

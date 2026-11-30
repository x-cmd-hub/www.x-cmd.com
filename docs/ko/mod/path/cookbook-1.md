---
url: /ko/mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - PATH 변수 다루기

## PATH 디렉터리 인터랙티브로 보기

`x path` 명령을 실행하면 **x-cmd**가 PATH로 추가된 디렉터리와 더 자세한 정보를 볼 수 있는 인터랙티브 앱을 제공합니다.

```sh
x path
```

![x path](/ko/image/mod/path.1_1.webp)

인터랙티브 앱에서 왼쪽 열은 PATH로 추가된 디렉터리를, 오른쪽 열은 그 디렉터리에 들어 있는 실행 파일을 보여 줍니다. 앱에서는 실행 파일 정보를 한층 더 볼 수도 있습니다.

::: tip
항목을 선택하고 Enter 키를 누르면, 선택한 디렉터리로 이동하거나 PATH에서 제거하는 등 다음 단계 동작 메뉴가 나타납니다.
:::

## rm 하위 명령어로 PATH에서 디렉터리 제거하기

`x path`는 현재 세션 환경의 PATH 변수에만 영향을 주며, 전역 환경의 PATH 변수에는 영향을 주지 않습니다.

예를 들어 현재 세션 환경의 PATH 변수로 추가된 `/opt/homebrew/bin` 디렉터리를 제거하려면:

```sh
x path rm /opt/homebrew/bin
```

## uniq 하위 명령어로 PATH에서 중복 디렉터리 제거하기

PATH에 동일한 디렉터리가 여러 개 있을 때 `x path rm <dir>` 명령을 쓰면 그 디렉터리의 모든 항목이 PATH에서 제거됩니다.

중복 디렉터리를 제거하고 싶다면 `x path uniq` 명령을 실행해 빠르게 정리할 수 있습니다.

```sh
x path uniq
```

::: info
x path uniq는 PATH에서 중복 디렉터리를 빠르게 제거해 PATH를 깔끔하게 유지합니다
:::

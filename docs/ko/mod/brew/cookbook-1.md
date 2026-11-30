---
url: /ko/mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - 인터랙티브 UI 와 미러 관리

## 인터랙티브 소프트웨어 검색

`x brew` 명령을 실행하면 **x-cmd** 가 `fzf` 기반 인터랙티브 APP 을 띄워 줍니다. 사용자는 여기서 다양한 소프트웨어 도구와 설치 정보를 검색할 수 있습니다.

```sh
x brew
```

![x brew](/ko/image/mod/brew.1_1.webp)

인터랙티브 APP 에서 왼쪽 열에는 소프트웨어 도구의 패키지 이름이, 오른쪽 패널에는 버전과 의존 관계 같은 설치 정보가 표시됩니다.

## Homebrew 미러 소스 변경

`x brew` 는 `$HOMEBREW_PREFIX/etc/homebrew/brew.env` 파일로 `Homebrew` 다운로드 소스를 설정합니다.

다음 명령으로 `Homebrew` 다운로드 소스를 Tsinghua University 미러로 지정할 수 있습니다.

```sh
x brew mirror set tuna
```

그 밖에도 `x brew` 는 Alibaba Cloud, USTC 등 여러 미러 설정을 지원합니다. `x brew mirror ls` 를 실행하면 목록을 볼 수 있습니다.

## 자주 쓰는 명령어

::::ul
:::li 패키지 설치
```sh
x brew install node
```
:::

:::li 패키지 검색
```sh
x brew search python
```
:::

:::li 설치된 목록 보기
```sh
x brew list
```
:::

:::li 전체 업그레이드
```sh
x brew upgrade all
```
:::
::::

::: tip
macOS 에서 Homebrew 다운로드가 느리다면? `x brew mirror set tuna` 로 Tsinghua 미러로 전환해 보세요!
:::

---
[더 보기] brew 모듈에 대해 더 알고 싶다면 x-cmd 공식 웹사이트 - x-cmd.com/mod/brew 를 방문해 보세요

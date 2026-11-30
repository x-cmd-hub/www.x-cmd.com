---
url: /ko/mod/env/cookbook-2.md
---

# x env (2) - 소프트웨어 도구 관리 및 업그레이드

## 설치된 소프트웨어 업그레이드하기

`x env`는 소프트웨어 관리를 단순하게 만들어 줍니다. 새 기능을 쓰거나 알려진 문제를 고치기 위해 설치된 소프트웨어 도구를 업그레이드해야 한다면 `x env upgrade` 명령을 쓰면 됩니다.

예를 들어 `deno`를 업그레이드하려면:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] x env upgrade 출력 -->
![x env upgrade](/ko/image/mod/env.2_1.webp)

## 전역에서 활성화된 소프트웨어 도구 보기

`x env use`로 설치한 소프트웨어 도구를 편하게 확인하려고 `x env ls`는 인터랙티브 환경에서는 기본적으로 인터랙티브 앱을 제공합니다.

```sh
x env ls
```

<!-- [image] x env ls 인터랙티브 앱 -->
![x env ls 1](/ko/image/mod/env.2_2.webp)
<!-- [image] x env ls 다음 단계 단축 메뉴 -->
![x env ls 2](/ko/image/mod/env.2_3.webp)

- 인터랙티브 앱에서는:
    - **실시간 검색**: 입력창에 키워드를 입력해 특정 소프트웨어 도구를 빠르게 찾습니다.
    - **단축 메뉴**: 소프트웨어 도구를 선택하고 Enter 키를 누르면 업그레이드나 삭제 등 여러 가지 옵션이 나타납니다.

간단한 목록 형태를 선호한다면 다음과 같이 쓰세요:

```sh
x env ls | cat
```

<!-- [image] x env ls 목록 보기 -->
![x env ls 3](/ko/image/mod/env.2_4.webp)

이렇게 하면 한 줄씩 나열된 목록이 출력되어, 전역 환경에서 활성화된 소프트웨어 도구를 빠르게 파악할 수 있습니다.

## 설치된 모든 소프트웨어 도구 나열하기

전역에서 활성화되었는지와 무관하게 설치된 모든 소프트웨어 도구를 보려면 `-i` 옵션을 쓰면 됩니다:

```sh
x env ls -i
```

---
[More] env 모듈에 대해 더 자세히 알고 싶다면 x-cmd 웹사이트를 방문하세요 - x-cmd.com/mod/env

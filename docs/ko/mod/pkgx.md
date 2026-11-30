---
url: /ko/mod/pkgx.md
---
# x pkgx

pkgx 는 독립적이고 가벼운 범용 도구 실행기로, 사전에 설치하거나 설정하지 않고도 개발자가 모든 오픈 소스 도구를 바로 얻어 실행할 수 있도록 돕습니다.

개발 환경의 "버전 관리"와 "즉각적인 사용 가능성" 문제를 해결하는 것을 목표로 하며, 공식 웹사이트는 https://pkgx.dev/ 입니다.

## 예시

대화형 APP으로 사용 가능한 모든 패키지 검색 ( `x pkgx ls` 와 동일)

```sh
x pkgx
```

시스템에 설치하거나 등록하지 않고 PATH도 변경하지 않은 채 bun 소프트웨어 사용

```sh
x pkgx bun --eval 'console.log("hello world")'
```

현재 실행 환경에 fzf를 추가하여 fzf 명령을 직접 실행할 수 있게 함

```sh
eval "$(x pkgx +fzf)"
```

'pkgx --help' 명령과 동일

```sh
x pkgx -- --help
```

## 사용법

```sh
x pkgx [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `pkgx` 하위 명령이나 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pkgx --install](/ko/mod/pkgx/--install.md) | 지정된 버전의 pkgx 설치 |
| [x pkgx --uninstall](/ko/mod/pkgx/--uninstall.md) | pkgx 제거 |
| [x pkgx --activate](/ko/mod/pkgx/--activate.md) | pkgx 활성화 |
| [x pkgx --deactivate](/ko/mod/pkgx/--deactivate.md) | pkgx 비활성화 |
| [x pkgx --upgrade](/ko/mod/pkgx/--upgrade.md) | pkgx 를 최신 버전으로 업데이트 |
| [x pkgx ddgo](/ko/mod/pkgx/ddgo.md) | docs.pkgx.sh 웹사이트에서 지정한 내용 검색 |
| [x pkgx ls](/ko/mod/pkgx/ls.md) | pkgx 가 지원하는 패키지 나열 |
| [x pkgx --](/ko/mod/pkgx/--.md) | pkgx 명령을 직접 실행 |

---
url: /ko/mod/asdf.md
---
# x asdf

asdf는 Ruby, Node.js, Elixir, Erlang 등 다양한 개발 언어 환경과 소프트웨어 도구의 설치를 지원하는 확장 가능한 버전 관리자입니다.


::: tip
asdf 에코시스템은 git 명령에 의존하므로 환경에 git이 없으면 asdf로 일부 소프트웨어를 설치할 때 실패할 수 있습니다.
:::

::: tip asdf 모듈은 이제 Go로 다시 작성된 asdf 버전(v0.16.0 이상)을 지원합니다.
이전의 Bash 기반 구현(v0.15.0 이하 등)과 비교하면 새 버전은 내부 구조가 크게 변경되었습니다.

원활한 전환을 위해 사용자가 공식 업그레이드 가이드를 읽기를 권장합니다: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## 예시

대화형 app을 열어 소프트웨어를 검색하고 설치를 진행합니다

```sh
x asdf
```

전역 환경에서 Node.js를 설치하고 사용합니다

```sh
x asdf use nodejs
```

설치된 Node.js를 제거합니다

```sh
x asdf unuse nodejs
```

asdf를 비활성화하여 asdf로 설치한 소프트웨어가 바로 실행되지 않도록 합니다

```sh
x asdf --deactivate
```

## 사용법

```sh
x asdf [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `asdf` 하위 명령이나 옵션을 확장합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x asdf --install](/ko/mod/asdf/--install.md) | 지정된 버전의 asdf를 설치합니다 |
| [x asdf --uninstall](/ko/mod/asdf/--uninstall.md) | asdf를 제거하고 관련 데이터(HOME 디렉터리의 .asdf 디렉터리)를 삭제합니다 |
| [x asdf --activate](/ko/mod/asdf/--activate.md) | asdf를 활성화하여 전역으로 설치된 소프트웨어를 바로 실행할 수 있게 합니다 |
| [x asdf --deactivate](/ko/mod/asdf/--deactivate.md) | asdf를 비활성화하면 새로 시작한 셸은 PATH 등의 asdf 환경 변수를 자동으로 로드하지 않습니다. 그 결과 asdf로 전역 설치한 소프트웨어에 접근할 수 없게 됩니다. |
| [x asdf --upgrade](/ko/mod/asdf/--upgrade.md) | Asdf를 최신 버전으로 업데이트합니다 |
| [x asdf ls](/ko/mod/asdf/ls.md) | 설치된 소프트웨어를 나열합니다 |
| [x asdf lr](/ko/mod/asdf/lr.md) | 설치 가능한 소프트웨어를 나열합니다 |
| [x asdf use](/ko/mod/asdf/use.md) | 지정 패키지의 플러그인을 다운로드하고 지정 버전을 설치한 뒤 전역 버전으로 설정합니다. (확장 기능으로 plugin add + install + set --home과 동일) |
| [x asdf unuse](/ko/mod/asdf/unuse.md) | 지정 패키지를 제거하고 해당 플러그인을 삭제합니다. (plugin remove와 동일) |
| [x asdf ddgo](/ko/mod/asdf/ddgo.md) | DuckDuckGo를 사용해 공식 GitHub 저장소에서 소프트웨어 관련 정보를 검색합니다 |
| [x asdf ddgoai](/ko/mod/asdf/ddgoai.md) | DuckDuckGo와 AI 모듈을 사용하여 asdf 소프트웨어 콘텐츠 목록을 요약합니다 |
| [x asdf --](/ko/mod/asdf/--.md) | asdf 명령을 직접 실행합니다 |

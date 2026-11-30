---
url: /ko/mod/winget.md
---
# x winget

WSL2 또는 Git Bash 터미널에서 명령줄로 winget 설치 관리자를 호출하여 Windows 패키지를 빠르게 설치, 업데이트, 관리합니다

## 예시

설치된 모든 소프트웨어를 나열

```sh
x winget ls
```

winget을 사용하여 7zip을(를) 설치합니다

```sh
x winget install 7zip
```

이미지 소스를 중국 국내 미러로 설정

```sh
x winget mirror set ustc
```

프록시 서버 매개변수를 127.0.0.1:8080(으)로 설정

```sh
x winget proxy use 127.0.0.1:8080
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x winget mirror](/ko/mod/winget/mirror.md) | winget의 미러 소스 관리 |
| [x winget install](/ko/mod/winget/install.md) | 지정된 애플리케이션을 설치합니다 |
| [x winget proxy](/ko/mod/winget/proxy.md) | winget이 사용하는 현재 프록시를 표시하거나 변경합니다 |
| [x winget ls](/ko/mod/winget/ls.md) | 설치된 소프트웨어를 나열합니다 |
| [x winget la](/ko/mod/winget/la.md) | 설치 가능한 소프트웨어를 나열합니다 |
| [x winget ddgo](/ko/mod/winget/ddgo.md) | learn.microsoft.com 및 github.com/microsoft/winget-pkgs에서 관련 정보를 검색하기 위해 DuckDuckGo를 사용합니다 |
| [x winget ddgoai](/ko/mod/winget/ddgoai.md) | DuckDuckGo와 AI 모듈을 사용하여 learn.microsoft.com 및 github.com/microsoft/winget-pkgs의 관련 정보를 요약하고 필터링합니다 |
| [x winget --](/ko/mod/winget/--.md) | winget 기본 명령을 실행합니다 |

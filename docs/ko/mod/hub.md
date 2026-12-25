---
url: /ko/mod/hub.md
---
# x hub

`hub`는 x-cmd 클라우드 서비스를 기반으로 한 스크립트 관리 도구로, 사용자가 스크립트를 위한 개인 클라우드 공간을 만들도록 설계되었습니다.

스크립트를 클라우드에 안전하게 암호화하여 저장할 수 있으며, 쉽게 확인하고 실행하고 기기 간에 공유할 수 있습니다.


::: tip
AI 에이전트는 `x hub login`을 직접 실행하여 로그인 URL을 얻고, 그 URL을 사용자에게 보내 브라우저에서 인증하도록 할 수 있습니다
:::

::: tip
hub 모듈을 사용하려면 x-cmd hub 계정이 필요합니다. GitHub 또는 WeChat 로그인을 지원합니다.
:::


## 예시

Hub 계정으로 로그인하기. AI 에이전트는 이 명령을 직접 실행하고 출력된 URL을 사용자에게 보내 인증을 받을 수 있습니다

```sh
x hub login
```

로컬 파일 example.txt 을 클라우드 me:example.txt 에 업로드하고 공개 파일로 설정하기

```sh
x hub file put --public example.txt
```

지식 베이스에서 질문에 대한 답을 검색합니다.

```sh
x hub rag ask "x-cmd 如何使用"
```

로컬 파일을 클라우드에 업로드하기

```sh
x hub file put <local_path> <remote_path>
```

클라우드에서 파일 다운로드하기

```sh
x hub file get <remote_path>
```

지정한 클라우드 디렉터리의 파일 나열 (기본값은 루트)

```sh
x hub file ls [<path>]
```

클라우드 파일 내용 보기

```sh
x hub file cat [<username>:]<path>
```

파일 공유 링크 만들기

```sh
x hub share <remote_path>
```

지식 베이스에서 질문 검색하기

```sh
x hub rag ask <question>
```

파일을 개인 지식 베이스에 업로드하기

```sh
x hub rag upload <file>
```

스크립트를 클라우드에서 바이너리로 컴파일하기

```sh
x hub cc <file>
```

계정 정보와 저장 공간 사용량 보기

```sh
x hub info
```

파일을 공개로 만들기

```sh
x hub access set --public <path>
```

사용 가능한 모든 Skill 템플릿 나열하기

```sh
x hub site skill ls
```

Skill 템플릿을 사용하여 AI 사이트 만들기

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## 소개



hub 모듈은 x-cmd 클라우드 서비스를 통해 사용자가 파일 클라우드 호스팅을 편리하게 관리하도록 돕고, x-cmd의 x 명령으로 클라우드 스크립트를 실행할 수 있게 해 줍니다.


- 이중 파일 암호화로 사용자 개인정보를 보호합니다. 서버조차 데이터에 접근할 수 없습니다.
- posix 파일 조작 덕분에 `ls/cat` 같은 명령어에 익숙한 사용자도 쉽게 시작할 수 있습니다.
- 파일 공유를 지원해, 사용자가 클라우드 파일을 다른 사람과 나눌 수 있습니다.



## 주요 기능 - 클라우드 파일 관리와 공유



hub은 posix 파일 관리 설계를 참고해 파일 관리 기능을 구현했습니다.


1. **posix풍 파일 조작**: `ls/cat/rm` 같은 posix 명령어를 물려받아, 이 명령어로 클라우드 파일을 관리할 수 있어 로컬 파일 관리와 비슷합니다.
2. **파일 업로드와 다운로드**: `put/download` 명령어로 클라우드 파일을 올리고 내려받을 수 있습니다. 암호화된 파일 업로드를 지원하는 `eput` 기능도 제공합니다.
3. **더 안전한 파일 공유**: 파일은 전체 과정에서 암호화된 형태로 전송되고, 내려받은 뒤 클라이언트에서 복호화됩니다. (암호화로 업로드한 파일에 한함)
4. **링크 파일**: x-cmd 클라우드 서버에 파일을 올릴 필요가 없는 고유한 링크 문법입니다. x-cmd 서버는 사용자의 파일 URL만 클라우드에 기록합니다. 파일을 실행해야 할 때 hub이 URL에 해당하는 파일을 자동으로 내려받은 뒤 실행합니다.



## 사용자 정보 보안 확보



`x hub`의 정보 보안은 주로 키 관리와 파일 보안에 관해 있습니다:


1. **파일 보안**: `eput` 기능을 쓸 때 x-cmd는 종단 간 암호화 기술로 사용자 파일을 암호화한 뒤 클라우드에 올립니다. x-cmd는 클라우드에서 사용자 관련 평문 파일을 전혀 받지 않습니다.
2. **키 관리**: 종단 간 암호화 과정에서 x-cmd는 클라이언트 쪽에서 키 쌍을 생성하고 암호화한 뒤 클라우드에 올립니다. 사용자가 기기를 바꿀 때는 x-cmd 클라우드에서 암호화된 키 쌍을 직접 받아, 로컬에서 입력한 비밀번호로 복호화한 뒤 쓸 수 있습니다.



> `eput` 기능을 처음 사용할 때 x-cmd는 사용자의 키를 보호할 비밀번호를 입력하라고 안내합니다. 기기를 바꾼 뒤에도 원본 키의 전송을 걱정할 필요가 없습니다. 설정한 비밀번호를 입력하면 계속 x-cmd 클라우드 파일을 관리할 수 있습니다.



참고로, 개인 키의 비밀번호를 잊어버리고 평문 개인 키 파일도 잃어버리면 파일을 복호화할 수 없습니다. 비밀번호를 최대한 잘 기억해 두세요.



## x-cmd 계정 관리와 사용자 이름 메커니즘



hub은 x-cmd 계정 정보를 관리하는 데도 쓸 수 있습니다. x-cmd는 GitHub와 WeChat 로그인을 지원합니다. 처음 로그인하면 자동으로 계정이 만들어집니다. 로그인 후에는 hub 클라우드 파일 관리 기능을 사용할 수 있습니다.



hub에는 사용자 이름 관련 메커니즘도 있습니다. `account`로 사용자 이름을 확인할 수 있습니다. 기본 사용자 이름은 `u-<user id>`입니다. 사용자 이름을 바꾸고 싶다면 `account rename`으로 할 수 있습니다. 사용자 이름 접두사는 `u-`로 고정입니다.



현재 사용자는 x-cmd에서 사용자 이름 대신 `me`를 쓸 수 있습니다. 예를 들어 `file cat me:example.txt`는 x-cmd에 저장된 클라우드 파일 example.txt의 내용을 볼 수 있게 해 줍니다.



## x-cmd와의 통합



hub은 x-cmd와 긴밀하게 통합되어 있습니다. `x` 명령으로 `<username|alias>:<file path>` 형식을 쓰면 클라우드 파일을 실행할 수 있습니다. 예를 들어 `x me:example.sh`로 클라우드 파일 example.sh를 실행할 수 있습니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub file](/ko/mod/hub/file.md) | 파일 관리 — 클라우드 파일 업로드, 다운로드 및 보기 |
| [x hub share](/ko/mod/hub/share.md) | 클라우드 파일의 공유 링크를 관리합니다(기본값은 생성).

파일 이름이 .zip으로 끝나면 백엔드가 자동으로 압축을 풀어 여러 파일 공유를 만들고, 그렇지 않으면 단일 파일 공유를 만듭니다. |
| [x hub rag](/ko/mod/hub/rag.md) | RAG 지식 베이스 — 개인 지식 문서 검색, 업로드 및 관리 |
| [x hub ai](/ko/mod/hub/ai.md) | AI 채팅 및 에이전트 서비스 |
| [x hub cc](/ko/mod/hub/cc.md) | 클라우드에서 스크립트를 바이너리로 컴파일(Go, Gop, Zig 지원), 기본적으로 현재 디렉터리에 다운로드합니다 |
| [x hub login](/ko/mod/hub/login.md) | 로그인/계정 등록 |
| [x hub account](/ko/mod/hub/account.md) | 계정 관리 — 정보 보기, 이름 변경, 연결, 플랜 업그레이드 |
| [x hub access](/ko/mod/hub/access.md) | 접근 제어 — 파일을 공개로 설정하거나 특정 사용자에게 접근 권한 부여 |
| [x hub org](/ko/mod/hub/org.md) | 조직 관리 — 조직 생성/삭제, 멤버 관리 |
| [x hub keypair](/ko/mod/hub/keypair.md) | 키 관리 — 암호화 키 쌍 생성, 업로드, 다운로드 |
| [x hub site](/ko/mod/hub/site.md) | AI 사이트 — Skill 템플릿 조회, AI 생성 웹페이지 생성 및 관리 |
| [x hub logout](/ko/mod/hub/logout.md) | 로그아웃하고 로컬 토큰 및 키 삭제 |
| [x hub info](/ko/mod/hub/info.md) | 계정 정보 보기 (이름, 지역, 이메일, 플랜, 저장 공간 사용량) |
| [x hub bind](/ko/mod/hub/bind.md) | 알림과 이메일 로그인을 위해 이메일 바인딩 |
| [x hub _advise](/ko/mod/hub/_advise.md) | 자동 완성 전용 명령이며 직접 호출해도 효과가 없습니다 |

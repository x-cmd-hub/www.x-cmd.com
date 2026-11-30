---
url: /ko/mod/neo.md
---
# x neo

Neofetch는 screenfetch의 업데이트 버전이며 "neo"는 "new"를 의미합니다.

X-CMD는 이를 매트릭스의 Neo로 해석합니다. 기본 서브명령

"fetch"는 neofetch와 유사한 기능을 제공합니다.



장기적으로 neo는 시스템 정보를 바탕으로 사용자가 운영 체제를 관리하고

이해하도록 돕는 AI 에이전트로 발전할 것입니다. 곧 "x neo chat"을 제공하여

대화형 운영 체제 지원을 가능하게 할 예정입니다.



현재 운영 체제, 커널, 가동 시간, 패키지, 셸, 데스크톱 환경, 창 관리자,

CPU, GPU, 메모리 등 시스템 정보를 배포판 ASCII 아트 로고와 함께 표시합니다.

표준 및 큰 ASCII 아트 로고, 여러 표시 모드(mini/std/all/llm/ui),

맞춤형 정보 위젯을 지원합니다.


::: tip 'x neo logo ls' 로 지원되는 모든 배포판 로고를 볼 수 있습니다
'x neo logo large &lt;name&gt;' 로 큰 ASCII 아트를 표시합니다

'x neo --cfg' 로 시작 동작을 구성합니다
:::


## 예시

기본 설정으로 시스템 정보 표시

```sh
x neo
```

사용 가능한 모든 시스템 정보 표시

```sh
x neo fetch --all
```

지원되는 모든 배포판 로고 나열

```sh
x neo logo ls
```

Arch Linux ASCII 아트 로고 출력

```sh
x neo logo print arch
```

큰 Arch Linux 로고 출력

```sh
x neo logo large arch
```

최소 시스템 정보 표시

```sh
x neo fetch --mini
```

로고 없이 시스템 정보 표시

```sh
x neo fetch --no-logo
```

시작 동작 구성

```sh
x neo --cfg
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x neo fetch](/ko/mod/neo/fetch.md) | 시스템 정보 표시 (기본 명령) |
| [x neo logo](/ko/mod/neo/logo.md) | 로고 작업 - ASCII 아트 로고 출력 |
| [x neo update](/ko/mod/neo/update.md) | neo 모듈 업데이트 |
| [x neo boot](/ko/mod/neo/boot.md) | 시작 시 표시를 위한 부팅 작업 |
| [x neo fastfetch](/ko/mod/neo/fastfetch.md) | fastfetch 명령 실행 |
| [x neo --cfg](/ko/mod/neo/--cfg.md) | neo 설정 구성 (시작, tmux, ssh 모드) |

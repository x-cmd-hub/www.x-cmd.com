---
url: /ko/mod/sudo.md
---
# x sudo

sudo/doas/su를 감싸서 사용자의 PATH와 환경 변수를 特권 프로세스에서도

그대로 사용할 수 있게 하면서 상승된 권한으로 명령을 실행합니다.


::: tip 대체 순서: sudo를 우선 사용하고, 이어서 doas, 마지막으로 su를 사용합니다.
sudo 인증에 실패하면 su로 다시 시도할지 묻습니다.
:::

::: tip su와 sudo의 차이: su는 `su <user> -s /bin/sh <script>` 를 통해 실행되며,
현재 사용자의 비밀번호가 아니라 root 비밀번호가 필요하고 기본적으로 root로 전환됩니다.

--suuser 로 사용자를 지정할 수 있으며, 지정하지 않으면 root입니다.
:::

::: tip 왜 맨 sudo 대신 x sudo인가: 예를 들어 `x env use jq` 로 jq를 HOME 아래에 설치하면,
sudo는 PATH를 초기화하므로 `sudo jq` 는 "command not found" 로 실패합니다.

PATH가 유지되는 `x sudo jq` 는 정상적으로 동작합니다.

HOME 아래에 설치된 소프트웨어(node, python 등)도 마찬가지입니다.
:::


## 예시

root 권한으로 시스템 hosts 파일 편집

```sh
x sudo vim /etc/hosts
```

패키지 인덱스 업데이트 (sudo/doas/su 자동 선택)

```sh
x sudo apt update
```

su를 사용하여 특정 사용자로 실행

```sh
x sudo --suuser admin whoami
```

sudo로 x-cmd 명령 실행 (PATH 유지)

```sh
x sudo hostname set myhost
```

## 사용법

```sh
x sudo <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 상승된 권한으로 실행할 명령과 인수 |

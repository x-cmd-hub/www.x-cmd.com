---
url: /ko/start/bsd.md
---

# BSD

🎯 이 문서는 `FreeBSD`, `OpenBSD`, `NetBSD` 같은 `BSD` 시스템에 `x-cmd`를 설치하는 방법을 설명합니다.

:::warning
`x-cmd`의 `BSD` 시스템 지원은 아직 개발 중입니다
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

상태: 설치는 성공하지만 일부 모듈이 제대로 동작하지 않습니다.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

상태:
- tar 명령어 압축 해제 문제가 해결해야 합니다
- OpenBSD는 ksh를 씁니다. 라이브러리 수준의 지원은 아직 제공하지 않습니다. 자동으로 이식성 있는 bash를 런타임으로 내려받아 사용합니다

## NetBSD

상태: 개발 환경을 준비해야 합니다.

## FAQ

:::details SSH 원격 배포 설치 {open}
ssh로 대상 호스트에 접속한다면 ssh 원격 설치 방법을 쓸 수 있습니다.

기본 원리는 scp로 x-cmd 올인원 설치 패키지를 원격 서버의 사용자 디렉터리에 배포하고, 압축 해제와 자동 설정을 실행하는 것입니다.
:::

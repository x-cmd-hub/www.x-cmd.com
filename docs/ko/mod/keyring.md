---
url: /ko/mod/keyring.md
---
# x keyring

시스템 수준에서 암호화된 로컬 노트: 키 / 자격 증명 / 중요한 정보(API 토큰 / SSH 개인 키 / DB 비밀번호 / TLS 인증서 / 서비스 계정 / 평문으로 두기 싫은 모든 민감 데이터)를 OS 기본 암호화 자격 증명 저장소(macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager)에 저장합니다. 시스템 보안으로 보호되며, 로컬 디스크에서 암호화된 상태로 보관됩니다. .env 파일이나 셸 기록 없이 여러 셸과 세션에서 사용할 수 있습니다. 기본 namespace는 x-cmd-&lt;UID&gt;입니다. 접근별 인증 / 네트워크 승인 / 기기 간 동기화에는 op/bw/vault를 사용하세요.


::: tip
사용 범위: 로컬 + OS 수준 암호화 + 저장 시 암호화 = 작은 암호화 노트. 적합함: 평문으로 두기 싫은 모든 것 — API 토큰 / SSH 개인 키 / DB 비밀번호 / 복구 코드 / TLS 클라이언트 인증서 / 서비스 계정. 적합하지 않음: 접근별 인증 / 네트워크 승인(`op/bw/vault`) / 기기 간 동기화(iCloud Keychain의 `cget/cset/cls`, 또는 다른 도구).
:::

::: tip
UID namespace: `--ns`의 기본값은 x-cmd-&lt;UID&gt;입니다. 같은 UID의 스크립트끼리는 서로 덮어씁니다(나중에 쓴 쪽이 이김). 독립된 슬롯이 필요하면 각각 `--ns`를 지정하세요(예: `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
`set` 입력: `printf '%s' "$pw" | x keyring set ...`를 권장합니다(`echo`는 끝에 개행이 붙으므로 피하세요). 또는 tty의 무음 프롬프트를 쓸 수 있습니다. 빈 비밀번호는 거부됩니다.
:::

::: tip
같은 UID의 스크립트는 모든 항목을 덤프할 수 있습니다: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. x keyring는 이 계층을 차단하지 않습니다 — 세 OS 모두 모델이 같습니다. 중요한 항목은 OS 키체인에 두지 말고, 정말 민감한 것은 op/bw/vault를 사용하세요.
:::

::: tip
`lock` / `unlock`가 실제로 동작하는 것은 macOS뿐이며, 다른 OS는 데몬 / 로그인 세션이 관리하므로 CLI 인터페이스가 없습니다. **핵심 흐름은 저장 시 암호화이며, lock/unlock는 선택 사항입니다.**
:::


## 예시

저장: 토큰 / 개인 키 / 중요 정보를 키체인 항목 (github, alice)에 기록합니다

```sh
x keyring set github alice
```

가져오기: 스크립트 안에서 $(x keyring get github alice)로 비밀값을 직접 읽습니다

```sh
x keyring get github alice
```

스크립트로: 평문이 셸 기록에 남지 않도록 stdin으로 비밀번호를 파이프합니다

```sh
printf '%s' "$pw" | x keyring set github alice
```

감사: 저장해 둔 항목이 무엇인지 확인합니다

```sh
x keyring ls
```

선택 사항: macOS에서는 실제 키체인 잠금. Linux / Windows는 데몬이 관리하므로 no-op + 안내만 표시

```sh
x keyring lock
```

iCloud Keychain (macOS): `set`과 같지만 Apple 기기와 동기화됩니다

```sh
x keyring cset github alice
```

백엔드 전환: Linux에서는 SecretService / KWallet, macOS에서는 Keychain

```sh
x keyring backend set secret_service
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x keyring get](/ko/mod/keyring/get.md) | 키체인에서 이미 저장된 비밀번호를 가져오기 |
| [x keyring get_](/ko/mod/keyring/get_.md) | 스크립트 친화적인 get — 변수로 기록합니다. 스크립트에서 바이트 단위로 왕복할 때 적합합니다 |
| [x keyring set](/ko/mod/keyring/set.md) | 키체인에 비밀번호를 기록합니다. namespace 기본값은 x-cmd-&lt;UID&gt;이며, 비밀번호는 stdin으로 전달합니다(또는 tty 무음 프롬프트) |
| [x keyring ls](/ko/mod/keyring/ls.md) | 항목 나열(기본값은 현재 UID 자신의 것). 출력 형식은 service&lt;TAB&gt;namespace |
| [x keyring rm](/ko/mod/keyring/rm.md) | 항목 삭제 |
| [x keyring lock](/ko/mod/keyring/lock.md) | 선택 사항. macOS에서는 실제 잠금, 다른 OS는 no-op + 안내 |
| [x keyring unlock](/ko/mod/keyring/unlock.md) | 선택 사항. macOS에서는 실제 잠금 해제, 다른 OS는 no-op + 안내(데몬 관리) |
| [x keyring cget](/ko/mod/keyring/cget.md) | iCloud Keychain 읽기(macOS 전용, `c` = cloud). 로그인 키체인을 우회하고 Apple 기기 간에 동기화됩니다 |
| [x keyring cget_](/ko/mod/keyring/cget_.md) | 스크립트 친화적인 cget — iCloud Keychain에서 변수로 읽습니다. 스크립트에서 바이트 단위로 왕복할 때 적합합니다 |
| [x keyring cset](/ko/mod/keyring/cset.md) | iCloud Keychain에 쓰기(macOS 전용). Apple 기기와 동기화됩니다 |
| [x keyring cls](/ko/mod/keyring/cls.md) | iCloud Keychain 나열(macOS 전용) |
| [x keyring crm](/ko/mod/keyring/crm.md) | iCloud Keychain에서 삭제(macOS 전용) |
| [x keyring backend](/ko/mod/keyring/backend.md) | OS 백엔드를 전환하거나 조회(keychain / secret_service / kwallet / windows / null) |

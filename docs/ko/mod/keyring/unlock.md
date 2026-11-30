---
url: /ko/mod/keyring/unlock.md
---
# x keyring unlock

선택 사항. macOS에서는 실제 잠금 해제, 다른 OS는 no-op + 안내(데몬 관리)


::: tip
macOS 전용: 다른 OS의 키체인은 데몬 / 로그인 세션이 잠금 해제를 관리하므로 CLI로 해제할 수 없습니다. Linux의 secret_service / kwallet는 사용자 로그인 시 자동으로 잠금이 해제되고, Windows CM도 로그온 시 해제됩니다. 강제로 다시 해제하려면 로그아웃 후 다시 로그인하세요.
:::


## 예시

macOS는 비밀번호를 묻습니다. 다른 OS는 no-op + 안내

```sh
x keyring unlock
```

macOS 스크립트: 비밀번호를 한 번 전달해 잠금 해제

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## 사용법

```sh
x keyring unlock
```
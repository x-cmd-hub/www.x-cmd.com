---
url: /ko/mod/keyring/ls.md
---
# x keyring ls

항목 나열(기본값은 현재 UID 자신의 것). 출력 형식은 service&lt;TAB&gt;namespace


::: tip
열거 가능 여부는 백엔드가 결정합니다: keychain은 `security dump-keychain`을 파싱해 실제 genp 목록을 얻고, KWallet는 `kwalletcli5 -l`을, SecretService는 전역 목록이 없어 `secret-tool search service <svc>`만 지원합니다. Linux에서 `-a`(모든 namespace 나열)는 대개 비어 있으며 이는 의도된 동작입니다
:::


## 예시

현재 UID의 항목을 나열합니다

```sh
x keyring ls
```

service로 필터링

```sh
x keyring ls github
```

특정 namespace의 항목을 보여줍니다

```sh
x keyring ls --ns alice
```

모든 namespace 나열(UID 격리 우회)

```sh
x keyring ls -a
```

## 사용법

```sh
x keyring ls [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선택적 service 필터 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | 모든 namespace 나열(UID 격리 우회) |

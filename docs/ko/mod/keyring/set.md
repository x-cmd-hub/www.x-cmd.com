---
url: /ko/mod/keyring/set.md
---
# x keyring set

키체인에 비밀번호를 기록합니다. namespace 기본값은 x-cmd-&lt;UID&gt;이며, 비밀번호는 stdin으로 전달합니다(또는 tty 무음 프롬프트)


::: tip
위치 인자 순서: service 먼저, 선택적 password 다음. namespace 는 더 이상 위치 인자가 아니라 `--ns` 로 지정합니다
:::


## 예시

tty에서 비밀번호를 조용히 요청

```sh
x keyring set github alice
```

스크립트에서는 stdin으로 전달합니다(printf 권장, echo 피하기)

```sh
printf '%s' "$pw" | x keyring set github alice
```

기본 namespace를 재정의해 deploy-bot 전용 슬롯을 만듭니다

```sh
x keyring set --ns deploy-bot github alice
```

## 사용법

```sh
x keyring set [FLAGS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | service 이름 |
| `#2` | password(생략하면 stdin / tty 프롬프트에서 읽습니다) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-&lt;UID&gt;) |

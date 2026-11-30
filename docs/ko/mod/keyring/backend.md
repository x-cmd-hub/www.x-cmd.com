---
url: /ko/mod/keyring/backend.md
---
# x keyring backend

OS 백엔드를 전환하거나 조회(keychain / secret_service / kwallet / windows / null)


::: tip
우선순위: 환경 변수 &gt; 마커 파일 &gt; OS 자동 감지(Darwin = keychain, Linux = secret_service, Windows = 로컬 Credential Manager).
:::

::: tip
`windows` 백엔드: Windows Credential Manager에 저장합니다(`x keyring backend set windows`). 첫 호출에는 약 1초의 콜드 스타트가 있으며, 접근 빈도가 낮으면 문제가 없습니다.
:::

::: tip
`null` = 키체인 비활성화. CI / 샌드박스에 유용합니다.
:::


## 예시

사용 가능한 백엔드를 나열합니다

```sh
x keyring backend ls
```

현재 적용 중인 백엔드를 보여줍니다

```sh
x keyring backend get
```

secret_service로 고정

```sh
x keyring backend set secret_service
```

Windows Credential Manager로 고정

```sh
x keyring backend set windows
```

키체인을 완전히 비활성화(모든 작업 거부)

```sh
x keyring backend set null
```

## 사용법

```sh
x keyring backend
```
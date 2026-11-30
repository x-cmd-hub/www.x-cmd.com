---
url: /ko/mod/mac/airdrop.md
---
# x mac airdrop

AirDrop 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac airdrop status](#x-mac-airdrop-status) | 현재 AirDrop 가시성 상태 확인 |
| [x mac airdrop set](#x-mac-airdrop-set) | AirDrop 가시성 모드 설정 |


### x mac airdrop status

현재 AirDrop 가시성 상태 확인


- **사용법**:

```sh
x mac airdrop status
```

### x mac airdrop set

AirDrop 가시성 모드 설정


- **예시**:

현재 AirDrop 가시성 상태 확인

```sh
x mac airdrop status
```

AirDrop이 연락처에만 표시되도록 설정

```sh
x mac airdrop set contacts
```

- **사용법**:

```sh
x mac airdrop set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 가시성 모드<br>`everyone` &#124; `contacts` &#124; `off` |

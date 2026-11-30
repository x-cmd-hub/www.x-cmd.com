---
url: /ko/mod/bwh/sshkey.md
---
# x bwh sshkey

VPS의 SSH 키를 관리합니다.

## 예시

현재 VPS와 연결된 SSH 키를 가져와 표시합니다.

```sh
x bwh sshkey get
```

현재 VPS의 SSH 키를 업데이트합니다.  새 SSH 키를 인자로 제공하세요.

```sh
x bwh sshkey update <new_sshkey>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Hypervisor Vault에서 VM별 SSH 키 업데이트. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Hypervisor Vault에 저장된 SSH 키와 Billing Portal에 저장된 키를 가져오기. |


### x bwh sshkey update

Hypervisor Vault에서 VM별 SSH 키 업데이트.


- **사용법**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Hypervisor Vault에 저장된 SSH 키와 Billing Portal에 저장된 키를 가져오기.


- **사용법**:

```sh
x bwh sshkey get
```
---
url: /ko/mod/env/var.md
---
# x env var

환경을 백업하거나 복구한다

## 예시

백업에서 HELLO 환경 변수 복원

```sh
x env var recover HELLO
```

모든 변수가 기록한 환경을 복원

```sh
x env var recoverall
```

현재 node와 java의 PATH를 np, jp 변수에 기록; node 환경 백업

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

np 및 jp 변수에 기록된 환경을 복원

```sh
x env var recover np jp
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | 환경 변수 백업 |
| [x env var get_backup](#x-env-var-get-backup) | 백업된 환경 변수의 값 보기 |


### x env var backup

환경 변수 백업


- **사용법**:

```sh
x env var backup
```

### x env var get_backup

백업된 환경 변수의 값 보기


- **사용법**:

```sh
x env var get_backup
```
---
url: /ko/mod/env/depend.md
---
# x env depend

패키지 의존성을 확인한다

## 예시

node에 의존하는 설치된 패키지 찾기

```sh
x env depend dependency node
```

ts-node 패키지의 의존성을 찾기

```sh
x env depend dependent ts-node
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | 지정된 패키지의 의존성을 찾기 |
| [x env depend dependency](#x-env-depend-dependency) | 지정된 소프트웨어에 의존하는 설치된 패키지 찾기 |


### x env depend dependent

지정된 패키지의 의존성을 찾기


- **사용법**:

```sh
x env depend dependent
```

### x env depend dependency

지정된 소프트웨어에 의존하는 설치된 패키지 찾기


- **사용법**:

```sh
x env depend dependency
```
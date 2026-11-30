---
url: /ko/mod/pkg/boot.md
---
# x pkg boot

패키지에 필요한 환경 변수를 설정합니다. 예를 들어 java의 JAVA_HOME

## 예시

node에 필요한 환경 변수를 설정합니다

```sh
x pkg boot node
```

## 사용법

```sh
x pkg boot [OPTIONS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |
| `#2` | 패키지 버전, 지정하지 않으면 기본 버전이 사용됩니다 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |

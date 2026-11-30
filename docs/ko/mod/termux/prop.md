---
url: /ko/mod/termux/prop.md
---
# x termux prop

Termux의详细系统属性信息(거의 천 개 항목)를 출력합니다. getprop 명령 출력을 보기 좋게 정리합니다.

## 예시

Termux 속성 정보를 봅니다. x termux pp ls와 같습니다

```sh
x termux pp
```

모든 Termux 속성 정보를 출력하고 grep으로 특정 속성을 필터링합니다.

```sh
x termux pp | grep <property>
```

모든 Termux 속성 정보를 출력하고 정규식으로 "sms"로 시작하는 속성을 필터링합니다. x termux pp ls ^sms와 같습니다

```sh
x termux pp ^sms
```

모든 Termux 속성 정보를 JSON 형식으로 출력하고 정규식으로 "sms"로 시작하는 속성을 필터링합니다. x termux pp ls -j ^sms와 같습니다

```sh
x termux pp -j ^sms
```

특정 Termux 속성 정보를 가져옵니다 - gsm.sim.operator.alpha. getprop gsm.sim.operator.alpha와 같습니다

```sh
x termux pp get gsm.sim.operator.alpha
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | 모든 Termux 속성 정보를 출력합니다. x termux pp의 기본 서브 명령입니다. |
| [x termux prop get](#x-termux-prop-get) | 특정 Termux 속성 정보를 가져옵니다. getprop 명령과 같습니다. 사용자가 getprop을 직접 호출하는 편이 더 좋습니다. |


### x termux prop ls

모든 Termux 속성 정보를 출력합니다. x termux pp의 기본 서브 명령입니다.


- **예시**:

모든 Termux 속성 정보를 JSON 형식으로 출력합니다.

```sh
x termux pp ls -j
```

- **사용법**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Termux 속성 정보를 필터링하는 정규식. |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-j`, `--json` | 모든 Termux 속성 정보를 JSON 형식으로 출력합니다. |
| `-y`, `--yml` | 모든 Termux 속성 정보를 YAML 형식으로 출력합니다. |


### x termux prop get

특정 Termux 속성 정보를 가져옵니다. getprop 명령과 같습니다. 사용자가 getprop을 직접 호출하는 편이 더 좋습니다.


- **사용법**:

```sh
x termux prop|pp get
```
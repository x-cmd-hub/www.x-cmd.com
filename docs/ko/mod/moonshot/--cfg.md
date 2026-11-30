---
url: /ko/mod/moonshot/--cfg.md
---
# x moonshot --cfg

apikey 등 설정 항목 관리

## 예시

기본 모델을 kimi-k2-0711-preview 로 설정합니다.

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

moonshot 모듈의 현재 설정을 출력합니다.

```sh
x moonshot --cfg cat
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | 설정 항목 출력 |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | 모델 선택 (기본값 kimi-latest) |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | 최대 토큰 수 설정, 필수는 아님 |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | moonshot 설정을 지정합니다 |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | 지정한 설정 항목을 삭제합니다 |


### x moonshot --cfg cat

설정 항목 출력


- **사용법**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

apikey


- **사용법**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

모델 선택 (기본값 kimi-latest)


- **사용법**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

최대 토큰 수 설정, 필수는 아님


- **사용법**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

moonshot 설정을 지정합니다


- **사용법**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | 모델 선택 (기본값 kimi-latest) |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | 최대 토큰 수 설정, 필수는 아님 |


### x moonshot --cfg set apikey=

apikey


- **사용법**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

모델 선택 (기본값 kimi-latest)


- **사용법**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

최대 토큰 수 설정, 필수는 아님


- **사용법**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

지정한 설정 항목을 삭제합니다


- **사용법**:

```sh
x moonshot --cfg|cfg rm
```
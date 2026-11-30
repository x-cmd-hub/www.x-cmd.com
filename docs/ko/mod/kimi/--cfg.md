---
url: /ko/mod/kimi/--cfg.md
---
# x kimi --cfg

설정 관리. apikey, 요청 기본 프록시 등의 설정을 관리할 수 있습니다

## 예시

kimi 모듈의 현재 설정 표시

```sh
x kimi --cfg cat
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | 설정 항목 출력 |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | 모델 선택 (기본값 kimi-for-code) |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | 최대 토큰 수 설정, 필수는 아님 |
| [x kimi --cfg set](#x-kimi-cfg-set) | kimi code 설정 지정 |


### x kimi --cfg cat

설정 항목 출력


- **사용법**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **사용법**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

모델 선택 (기본값 kimi-for-code)


- **사용법**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

최대 토큰 수 설정, 필수는 아님


- **사용법**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

kimi code 설정 지정


- **사용법**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | 모델 선택 (기본값 kimi-for-code) |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | 최대 토큰 수 설정, 필수는 아님 |


### x kimi --cfg set apikey=

apikey


- **사용법**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

모델 선택 (기본값 kimi-for-code)


- **사용법**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

최대 토큰 수 설정, 필수는 아님


- **사용법**:

```sh
x kimi --cfg|cfg set maxtoken=
```
---
url: /ko/mod/mistral/--cfg.md
---
# x mistral --cfg

apikey 등의 설정 항목 관리

## 예시

기본 모델을 mistral-small 로 설정합니다.

```sh
x mistral --cfg model="mistral-small"
```

mistral 모듈의 현재 설정을 출력합니다.

```sh
x mistral --cfg cat
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | 설정 항목 출력 |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | 모델 선택（기본값 mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | 최대 token 수 설정, 필수는 아님 |
| [x mistral --cfg set](#x-mistral-cfg-set) | mistral 설정하기 |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | 지정된 설정 항목 삭제 |


### x mistral --cfg cat

설정 항목 출력


- **사용법**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **사용법**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

모델 선택（기본값 mistral-pro）


- **사용법**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

최대 token 수 설정, 필수는 아님


- **사용법**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

mistral 설정하기


- **사용법**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | 모델 선택（기본값 mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | 최대 token 수 설정, 필수는 아님 |


### x mistral --cfg set apikey=

apikey


- **사용법**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

모델 선택（기본값 mistral-pro）


- **사용법**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

최대 token 수 설정, 필수는 아님


- **사용법**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

지정된 설정 항목 삭제


- **사용법**:

```sh
x mistral --cfg rm
```
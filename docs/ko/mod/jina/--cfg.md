---
url: /ko/mod/jina/--cfg.md
---
# x jina --cfg

apikey 등 설정 항목을 관리합니다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | 설정 항목 출력 |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | API 키 |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | 임베딩 모델 선택 |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | 리랭커 모델 선택 |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | 프록시 설정 |
| [x jina --cfg set](#x-jina-cfg-set) | jina 설정 지정 |
| [x jina --cfg rm](#x-jina-cfg-rm) | 지정된 설정 항목을 삭제합니다 |


### x jina --cfg cat

설정 항목 출력


- **사용법**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

API 키


- **사용법**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

임베딩 모델 선택


- **사용법**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

리랭커 모델 선택


- **사용법**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

프록시 설정


- **사용법**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

jina 설정 지정


- **사용법**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | 개인 토큰 |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | 임베딩 모델 선택 |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | 리랭커 모델 선택 |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | 프록시 설정 |


### x jina --cfg set apikey=

개인 토큰


- **사용법**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

임베딩 모델 선택


- **사용법**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

리랭커 모델 선택


- **사용법**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

프록시 설정


- **사용법**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

지정된 설정 항목을 삭제합니다


- **사용법**:

```sh
x jina --cfg|cfg rm
```
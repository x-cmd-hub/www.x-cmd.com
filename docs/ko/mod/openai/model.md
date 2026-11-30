---
url: /ko/mod/openai/model.md
---
# x openai model

모델 정보 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | 모든 모델 나열 |
| [x openai model ll](#x-openai-model-ll) | 상세 모델 정보 가져오기 |
| [x openai model set](#x-openai-model-set) | 기본 모델 설정 |
| [x openai model get](#x-openai-model-get) | 현재 사용 중인 모델 가져오기 |


### x openai model ls

모든 모델 나열


- **사용법**:

```sh
x openai model ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 출력 형식<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

상세 모델 정보 가져오기


- **사용법**:

```sh
x openai model ll
```

### x openai model set

기본 모델 설정


- **사용법**:

```sh
x openai model set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설정할 모델 |


### x openai model get

현재 사용 중인 모델 가져오기


- **사용법**:

```sh
x openai model get
```
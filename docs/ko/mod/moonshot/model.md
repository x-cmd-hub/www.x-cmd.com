---
url: /ko/mod/moonshot/model.md
---
# x moonshot model

모델 조회 및 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | 모든 모델 나열 |
| [x moonshot model set](#x-moonshot-model-set) | 모델 설정 |
| [x moonshot model get](#x-moonshot-model-get) | 현재 모델 가져오기 |


### x moonshot model ls

모든 모델 나열


- **사용법**:

```sh
x moonshot model ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 출력 형식<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

모델 설정


- **사용법**:

```sh
x moonshot model set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

현재 모델 가져오기


- **사용법**:

```sh
x moonshot model get
```
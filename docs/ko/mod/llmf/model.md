---
url: /ko/mod/llmf/model.md
---
# x llmf model

다운로드, 가져오기, 내보내기, 조회를 지원하는 로컬 모델 관리

## 예시

예시: 다운로드된 로컬 모델 나열

```sh
x llmf model ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | 기본 모델 설정 관리 |
| [x llmf model ls](#x-llmf-model-ls) | 로컬에 다운로드된 모델 목록 |
| [x llmf model la](#x-llmf-model-la) | 다운로드 가능한 모든 모델을 대화형으로 탐색 (TUI 인터페이스) |
| [x llmf model info](#x-llmf-model-info) | 모델 상세 정보 보기 |
| [x llmf model which](#x-llmf-model-which) | 모델의 로컬 저장 경로 조회 |
| [x llmf model download](#x-llmf-model-download) | 저장소에서 지정한 모델 다운로드 |
| [x llmf model export](#x-llmf-model-export) | 로컬 모델을 지정한 디렉터리로 내보내기 |
| [x llmf model import](#x-llmf-model-import) | 외부 GGUF 파일을 로컬 모델로 가져오기 |
| [x llmf model remove](#x-llmf-model-remove) | 로컬에 다운로드된 모델 삭제 |


### x llmf model default

기본 모델 설정 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | 현재 기본 모델 보기 |
| [x llmf model default set](#x-llmf-model-default-set) | 기본 모델 설정 |


### x llmf model default get

현재 기본 모델 보기


- **사용법**:

```sh
x llmf model default get
```

### x llmf model default set

기본 모델 설정


- **사용법**:

```sh
x llmf model default set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x llmf model ls

로컬에 다운로드된 모델 목록


- **사용법**:

```sh
x llmf model ls
```

### x llmf model la

다운로드 가능한 모든 모델을 대화형으로 탐색 (TUI 인터페이스)


- **사용법**:

```sh
x llmf model la
```

### x llmf model info

모델 상세 정보 보기


- **사용법**:

```sh
x llmf model info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x llmf model which

모델의 로컬 저장 경로 조회


- **사용법**:

```sh
x llmf model which <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x llmf model download

저장소에서 지정한 모델 다운로드


- **사용법**:

```sh
x llmf model download <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x llmf model export

로컬 모델을 지정한 디렉터리로 내보내기


- **예시**:

로컬 llava/llama-3-8b-v1_1/int4.gguf 모델을 대상 디렉터리로 내보내기

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **사용법**:

```sh
x llmf model export <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |
| `#2` | 대상 디렉터리 경로 |


### x llmf model import

외부 GGUF 파일을 로컬 모델로 가져오기


- **예시**:

소스 파일을 로컬 모델 llava/llama-3-8b-v1_1/int4.gguf(으)로 가져오기

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **사용법**:

```sh
x llmf model import <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소스 파일 경로 |
| `#2` | 대상 모델 이름 |


### x llmf model remove

로컬에 다운로드된 모델 삭제


- **사용법**:

```sh
x llmf model remove <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |

---
url: /ko/mod/whisper/model.md
---
# x whisper model

로컬 모델 관리

## 예시

모델 저장 위치 조회

```sh
x whisper model which <model name>
```

base 모델을 model/test 디렉터리로 내보내기

```sh
x whisper model export base model/test
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | 다운로드 가능한 모든 모델 나열 |
| [x whisper model which](#x-whisper-model-which) | 모델 저장 위치 조회 |
| [x whisper model download](#x-whisper-model-download) | 지정한 모델 다운로드 |
| [x whisper model export](#x-whisper-model-export) | 지정한 모델 내보내기 |
| [x whisper model import](#x-whisper-model-import) | 지정한 모델 가져오기 |
| [x whisper model rm](#x-whisper-model-rm) | 지정한 모델 삭제 |


### x whisper model ls

다운로드 가능한 모든 모델 나열


- **사용법**:

```sh
x whisper model ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | JSON 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |


### x whisper model which

모델 저장 위치 조회


- **사용법**:

```sh
x whisper model which <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x whisper model download

지정한 모델 다운로드


- **사용법**:

```sh
x whisper model download <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x whisper model export

지정한 모델 내보내기


- **사용법**:

```sh
x whisper model export <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |
| `#2` | 파일 경로 |


### x whisper model import

지정한 모델 가져오기


- **사용법**:

```sh
x whisper model import <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 경로 |
| `#2` | 모델 이름 |


### x whisper model rm

지정한 모델 삭제


- **사용법**:

```sh
x whisper model rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |

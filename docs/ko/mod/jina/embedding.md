---
url: /ko/mod/jina/embedding.md
---
# x jina embedding

벡터로 텍스트의 의미를 표현합니다

## 예시

'how are you' 문자열의 벡터 데이터를 생성합니다

```sh
x jina embed generate how are you
```

'license file' 문자열의 벡터 데이터를 생성합니다

```sh
x jina embed generate --file license
```

스트리밍으로 "how are you" 문자열의 벡터 데이터를 생성합니다

```sh
echo how are you | x jina embed generate -
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | 임베딩 모델 관리 |
| [x jina embedding generate](#x-jina-embedding-generate) | 임베딩 데이터를 생성합니다 |


### x jina embedding model

임베딩 모델 관리


- **예시**:

사용 가능한 임베딩 모델을 대화형으로 나열합니다

```sh
x jina embed model ls
```

임베딩 모델을 jina-embeddings-v2-base-en 으로 설정합니다

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | 사용 가능한 모든 임베딩 모델을 나열합니다 |
| [x jina embedding model set](#x-jina-embedding-model-set) | 임베딩 모델 설정 |
| [x jina embedding model get](#x-jina-embedding-model-get) | 현재 임베딩 모델 가져오기 |


### x jina embedding model ls

사용 가능한 모든 임베딩 모델을 나열합니다


- **사용법**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

임베딩 모델 설정


- **사용법**:

```sh
x jina embedding|embed model set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x jina embedding model get

현재 임베딩 모델 가져오기


- **사용법**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

임베딩 데이터를 생성합니다


- **예시**:

'how are you' 문자열의 벡터 데이터를 생성합니다

```sh
x jina embed generate how are you
```

'license file' 문자열의 벡터 데이터를 생성합니다

```sh
x jina embed generate --file license
```

- **사용법**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-d`, `--data` |  | 임베딩 데이터를 생성할 텍스트 |
| `-f`, `--file` |  | 파일의 내용을 임베딩 데이터를 생성할 텍스트로 사용합니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yml` | 결과를 YAML 형식으로 출력합니다 |

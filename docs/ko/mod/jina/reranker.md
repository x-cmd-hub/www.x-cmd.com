---
url: /ko/mod/jina/reranker.md
---
# x jina reranker

리랭커 데이터를 생성합니다

## 예시

모든 리랭커 모델을 나열합니다

```sh
x jina reranker model ls
```

'\n' 구분자로 LICENSE 파일을 분할하고 'how are you'의 벡터 표현과 가장 유사한 상위 3개 문장을 찾습니다

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

file a와 file b 중 어느 파일이 'how are you'의 내용과 가장 유사한지 확인합니다

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | 리랭커 모델 관리 |
| [x jina reranker generate](#x-jina-reranker-generate) | 리랭커 데이터를 생성합니다 |


### x jina reranker model

리랭커 모델 관리


- **예시**:

사용 가능한 임베딩 모델을 대화형으로 나열합니다

```sh
x jina reranker model ls
```

임베딩 모델을 jina-reranker-v1-base-en 으로 설정합니다

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | 사용 가능한 모든 리랭커 모델을 나열합니다 |
| [x jina reranker model set](#x-jina-reranker-model-set) | 리랭커 모델 설정 |
| [x jina reranker model get](#x-jina-reranker-model-get) | 현재 리랭커 모델 가져오기 |


### x jina reranker model ls

사용 가능한 모든 리랭커 모델을 나열합니다


- **사용법**:

```sh
x jina reranker model ls
```

### x jina reranker model set

리랭커 모델 설정


- **사용법**:

```sh
x jina reranker model set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 이름 |


### x jina reranker model get

현재 리랭커 모델 가져오기


- **사용법**:

```sh
x jina reranker model get
```

### x jina reranker generate

리랭커 데이터를 생성합니다


- **예시**:

'\n' 구분자로 LICENSE 파일을 분할하고 'how are you'의 벡터 표현과 가장 유사한 상위 3개 문장을 찾습니다

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

file a와 file b 중 어느 파일이 'how are you'의 내용과 가장 유사한지 확인합니다

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **사용법**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-t`, `--top` | 표시할 항목 수 |
| `--yml` | 결과를 YAML 형식으로 출력합니다 |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | 질의할 데이터 |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | 구분자 |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | 검색할 파일 |


### x jina reranker generate -q

질의할 데이터


- **사용법**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

구분자


- **사용법**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

검색할 파일


- **사용법**:

```sh
x jina reranker generate -f|--file <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 경로 |

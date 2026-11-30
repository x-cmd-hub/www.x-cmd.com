---
url: /ko/mod/skill/dir.md
---
# x skill dir

지정된 skill 디렉터리를 요약하고 목록 표시

## 예시

예시: 지정된 디렉터리의 skill 목록 표시

```sh
x skill dir ls --ws /path/to/test
```

예시: 작업 영역 skill 디렉터리 정보 요약

```sh
x skill dir sum --ws /path/to/test
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x skill dir ls](#x-skill-dir-ls) | 지정된 디렉터리의 skill 목록 표시 |
| [x skill dir sum](#x-skill-dir-sum) | skill 디렉터리 정보 요약 |


### x skill dir ls

지정된 디렉터리의 skill 목록 표시


- **예시**:

예시: 지정된 디렉터리의 skill 목록 표시

```sh
x skill dir ls --ws /path/to/test
```

- **사용법**:

```sh
x skill dir ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ws` | 디렉터리 경로 |


### x skill dir sum

skill 디렉터리 정보 요약


- **예시**:

예시: 작업 영역 skill 디렉터리 정보 요약

```sh
x skill dir sum --ws /path/to/test
```

- **사용법**:

```sh
x skill dir sum [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ws` | 디렉터리 경로 |

---
url: /ko/mod/gl/snippet.md
---
# x gl snippet

스니펫 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | 모든 스니펫 목록 |
| [x gl snippet add](#x-gl-snippet-add) | 새 스니펫 생성 |
| [x gl snippet get](#x-gl-snippet-get) | 단일 스니펫 가져오기 |
| [x gl snippet file](#x-gl-snippet-file) | 파일 원본 내용을 일반 텍스트로 반환 |
| [x gl snippet edit](#x-gl-snippet-edit) | 기존 스니펫 업데이트 |
| [x gl snippet rm](#x-gl-snippet-rm) | 기존 스니펫 삭제 |
| [x gl snippet public](#x-gl-snippet-public) | 모든 공개 스니펫 목록 |


### x gl snippet list

모든 스니펫 목록


- **사용법**:

```sh
x gl snippet list|ls
```

### x gl snippet add

새 스니펫 생성


- **사용법**:

```sh
x gl snippet add
```

### x gl snippet get

단일 스니펫 가져오기


- **사용법**:

```sh
x gl snippet get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 가져올 스니펫의 ID |


### x gl snippet file

파일 원본 내용을 일반 텍스트로 반환


- **사용법**:

```sh
x gl snippet file|f <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 가져올 스니펫의 ID |


### x gl snippet edit

기존 스니펫 업데이트


- **사용법**:

```sh
x gl snippet edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업데이트할 스니펫의 ID |


### x gl snippet rm

기존 스니펫 삭제


- **사용법**:

```sh
x gl snippet rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 삭제할 스니펫의 ID |


### x gl snippet public

모든 공개 스니펫 목록


- **사용법**:

```sh
x gl snippet public|p
```
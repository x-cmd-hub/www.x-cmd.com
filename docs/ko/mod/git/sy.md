---
url: /ko/mod/git/sy.md
---
# x git sy

git 동기화 작업

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | 추적을 동기화하고 원격 브랜치 연결 |
| [x git sy pull](#x-git-sy-pull) | 원격 동기화 pull |
| [x git sy push](#x-git-sy-push) | 원격 동기화 push |
| [x git sy run](#x-git-sy-run) | 원격 저장소 동기화 |


### x git sy track

추적을 동기화하고 원격 브랜치 연결


- **사용법**:

```sh
x git sy|sync track <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 로컬 브랜치 |
| `#2` | 원격 브랜치 |


### x git sy pull

원격 동기화 pull


- **사용법**:

```sh
x git sy|sync pull <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 원격 이름 |


### x git sy push

원격 동기화 push


- **사용법**:

```sh
x git sy|sync push <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 원격 이름 또는 URL |


### x git sy run

원격 저장소 동기화


- **사용법**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 원격 이름 또는 URL |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--clean`, `-c` | 미커밋 변경 사항이 있으면 stash에 저장 |

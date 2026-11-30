---
url: /ko/mod/gh/repo-topic.md
---
# x gh repo topic

저장소 토픽 관리

## 예시

x-cmd/x-cmd 저장소의 모든 토픽 나열

```sh
x gh repo topic add -r user/x-cmd bug
```

x-cmd 저장소에 bug 라는 토픽을 추가합니다

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | 저장소의 모든 토픽 나열 |
| [x gh repo topic add](#x-gh-repo-topic-add) | 저장소에 토픽 추가 |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | 저장소의 모든 토픽 교체 |


### x gh repo topic ls

저장소의 모든 토픽 나열


- **사용법**:

```sh
x gh repo topic ls
```

### x gh repo topic add

저장소에 토픽 추가


- **사용법**:

```sh
x gh repo topic add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소에 추가할 토픽(, 로 구분) |


### x gh repo topic replace

저장소의 모든 토픽 교체


- **사용법**:

```sh
x gh repo topic replace <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소에서 교체할 토픽(, 로 구분) |

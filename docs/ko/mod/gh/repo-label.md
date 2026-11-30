---
url: /ko/mod/gh/repo-label.md
---
# x gh repo label

저장소 이슈 라벨 관리

## 예시

x-cmd/x-cmd 저장소의 모든 라벨 나열

```sh
x gh repo label ls -r x-cmd/x-cmd
```

x-cmd/x-cmd 에 "enhancement" 라벨 생성

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

x-cmd/x-cmd 에서 "enhancement" 라벨 제거

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | 저장소의 모든 라벨 나열 |
| [x gh repo label create](#x-gh-repo-label-create) | 저장소용 라벨 생성 |
| [x gh repo label edit](#x-gh-repo-label-edit) | 저장소 라벨 업데이트 |
| [x gh repo label rm](#x-gh-repo-label-rm) | 저장소 라벨 삭제 |


### x gh repo label ls

저장소의 모든 라벨 나열


- **사용법**:

```sh
x gh repo label ls
```

### x gh repo label create

저장소용 라벨 생성


- **사용법**:

```sh
x gh repo label create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 라벨 이름 |


### x gh repo label edit

저장소 라벨 업데이트


- **사용법**:

```sh
x gh repo label edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 라벨 이름 |


### x gh repo label rm

저장소 라벨 삭제


- **사용법**:

```sh
x gh repo label rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 라벨 이름 |

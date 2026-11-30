---
url: /ko/mod/gh/repo-branch.md
---
# x gh repo branch

저장소 브랜치 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | 대화형 UI로 저장소 브랜치 표시 |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | 저장소 브랜치 목록 나열 |
| [x gh repo branch info](#x-gh-repo-branch-info) | 브랜치 상세 정보 표시 |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | 브랜치 참조 정보 표시 |
| [x gh repo branch create](#x-gh-repo-branch-create) | 저장소 브랜치 생성 |
| [x gh repo branch default](#x-gh-repo-branch-default) | 저장소 기본 브랜치 설정 |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | 저장소 브랜치 이름 변경 |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | 저장소 브랜치 삭제 |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | 저장소 보호 브랜치 관리 |


### x gh repo branch ls

대화형 UI로 저장소 브랜치 표시


- **예시**:

대화형 UI를 사용하여 x-cmd/x-cmd 저장소의 모든 브랜치를 나열

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

대화형 UI를 사용하여 x-cmd/x-cmd 저장소의 모든 보호 브랜치를 나열

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **사용법**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

저장소 브랜치 목록 나열


- **예시**:

터미널 테이블로 x-cmd/x-cmd 저장소의 모든 브랜치를 나열

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

터미널 테이블로 x-cmd/x-cmd 저장소의 모든 보호 브랜치를 나열

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **사용법**:

```sh
x gh repo branch ll
```

### x gh repo branch info

브랜치 상세 정보 표시


- **예시**:

x-cmd/x-cmd 저장소의 main 브랜치 세부 정보를 나열

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **사용법**:

```sh
x gh repo branch info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch ref

브랜치 참조 정보 표시


- **예시**:

x-cmd/x-cmd 의 main 브랜치 참조 정보 표시

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **사용법**:

```sh
x gh repo branch ref <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch create

저장소 브랜치 생성


- **사용법**:

```sh
x gh repo branch create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch default

저장소 기본 브랜치 설정


- **사용법**:

```sh
x gh repo branch default <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch rename

저장소 브랜치 이름 변경


- **사용법**:

```sh
x gh repo branch rename <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 새 브랜치 이름 |


### x gh repo branch rm

저장소 브랜치 삭제


- **사용법**:

```sh
x gh repo branch rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch protection

저장소 보호 브랜치 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | 보호 브랜치 목록 |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | 보호 브랜치 정보 |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | 저장소 보호 브랜치 설정 |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | 저장소 보호 브랜치 전략 제거 |


### x gh repo branch protection ls

보호 브랜치 목록


- **사용법**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

보호 브랜치 정보


- **사용법**:

```sh
x gh repo branch protection info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch protection set

저장소 보호 브랜치 설정


- **사용법**:

```sh
x gh repo branch protection set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x gh repo branch protection unset

저장소 보호 브랜치 전략 제거


- **사용법**:

```sh
x gh repo branch protection unset <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |

---
url: /ko/mod/git/part.md
---
# x git part

부분 저장소 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | git 저장소를 스파스 클론합니다. 최상위 파일만 포함합니다 |
| [x git part ls](#x-git-part-ls) | `git ls-tree`의 축약 별칭. 트리 객체 내용 나열 |
| [x git part set](#x-git-part-set) | `x git part checkout set`의 축약 별칭. 부분 체크아웃에 사용할 파일과 디렉터리 지정 |
| [x git part add](#x-git-part-add) | `x git part checkout add`의 축약 별칭. 부분 체크아웃에 파일 또는 폴더 추가 |
| [x git part checkout](#x-git-part-checkout) | 부분 체크아웃 모드 관리. 'git sparse-checkout' 의 래퍼 |


### x git part cl

git 저장소를 스파스 클론합니다. 최상위 파일만 포함합니다


- **사용법**:

```sh
x git part cl|clone <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 원격 저장소 URL |


### x git part ls

`git ls-tree`의 축약 별칭. 트리 객체 내용 나열


- **사용법**:

```sh
x git part ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 참조를 지정합니다. 기본값은 HEAD |


### x git part set

`x git part checkout set`의 축약 별칭. 부분 체크아웃에 사용할 파일과 디렉터리 지정


- **사용법**:

```sh
x git part set <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 파일 또는 디렉터리 |


### x git part add

`x git part checkout add`의 축약 별칭. 부분 체크아웃에 파일 또는 폴더 추가


- **사용법**:

```sh
x git part add <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 파일 또는 디렉터리 |


### x git part checkout

부분 체크아웃 모드 관리. 'git sparse-checkout' 의 래퍼


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | 부분 체크아웃 초기화 |
| [x git part checkout ls](#x-git-part-checkout-ls) | 부분 체크아웃의 파일과 폴더 나열 |
| [x git part checkout set](#x-git-part-checkout-set) | 부분 체크아웃의 파일과 디렉터리 설정 |
| [x git part checkout add](#x-git-part-checkout-add) | 부분 체크아웃에 파일 또는 폴더 추가 |
| [x git part checkout disable](#x-git-part-checkout-disable) | 부분 체크아웃 모드를 비활성화합니다. 전체 저장소 모드로 돌아갑니다 |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | 부분 체크아웃 모드를 다시 적용 |


### x git part checkout init

부분 체크아웃 초기화


- **사용법**:

```sh
x git part checkout|co init
```

### x git part checkout ls

부분 체크아웃의 파일과 폴더 나열


- **사용법**:

```sh
x git part checkout|co ls
```

### x git part checkout set

부분 체크아웃의 파일과 디렉터리 설정


- **사용법**:

```sh
x git part checkout|co set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 또는 디렉터리 이름. [ 기본값은 모든 파일과 디렉터리 ] |


### x git part checkout add

부분 체크아웃에 파일 또는 폴더 추가


- **사용법**:

```sh
x git part checkout|co add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 또는 디렉터리 |


### x git part checkout disable

부분 체크아웃 모드를 비활성화합니다. 전체 저장소 모드로 돌아갑니다


- **사용법**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

부분 체크아웃 모드를 다시 적용


- **사용법**:

```sh
x git part checkout|co reapply
```
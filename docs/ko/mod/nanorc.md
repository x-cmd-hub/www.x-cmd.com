---
url: /ko/mod/nanorc.md
---
# x nanorc

nano 구문 강조(126가지 파일 형식)와 권장 설정을 원클릭으로 설정합니다. 빠르게 활성화, 업데이트 또는 제거할 수 있습니다


::: tip 빠른 입력을 위한 명령 별칭:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## 예시

구문 강조가 적용된 nano 편집기를 설정합니다

```sh
x nanorc setup
```

nano 설정을 제거합니다

```sh
x nanorc tdown
```

설치된 구문 파일 나열하기

```sh
x nanorc ls
```

구문 파일을 최신 버전으로 업데이트

```sh
x nanorc update
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | nano 구문 강조 및 설정을 구성합니다 |
| [x nanorc tdown](#x-nanorc-tdown) | nano 설정 및 구문 강조 파일을 제거합니다 |
| [x nanorc update](#x-nanorc-update) | nano 구문 강조 파일을 최신 버전으로 업데이트 |
| [x nanorc ls](#x-nanorc-ls) | 설치된 nano 구문 강조 파일 나열하기 |
| [x nanorc status](#x-nanorc-status) | nano 설정 상태와 내용을 표시합니다 |


### x nanorc setup

nano 구문 강조 및 설정을 구성합니다


- **예시**:

nano 구문 강조 파일을 다운로드하고 구성합니다

```sh
x nanorc setup
```

- **사용법**:

```sh
x nanorc setup
```

### x nanorc tdown

nano 설정 및 구문 강조 파일을 제거합니다


- **예시**:

setup으로 설치된 모든 nano 설정 파일을 정리합니다

```sh
x nanorc tdown
```

- **사용법**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

nano 구문 강조 파일을 최신 버전으로 업데이트


- **예시**:

최신 구문 강조 파일을 다운로드합니다

```sh
x nanorc update
```

- **사용법**:

```sh
x nanorc update
```

### x nanorc ls

설치된 nano 구문 강조 파일 나열하기


- **예시**:

설치된 모든 nanorc 파일 표시하기

```sh
x nanorc ls
```

- **사용법**:

```sh
x nanorc ls
```

### x nanorc status

nano 설정 상태와 내용을 표시합니다


- **예시**:

~/.nanorc 상태와 x-cmd 스타일 활성화 여부를 표시합니다

```sh
x nanorc status
```

- **사용법**:

```sh
x nanorc status
```
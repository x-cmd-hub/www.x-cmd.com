---
url: /ko/mod/docker/fz.md
---
# x docker fz

fzf 기반의 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근할 수 있습니다


::: tip
- ctrl-w: 미리보기의 줄바꿈 전환
- ctrl-r: 미리보기 크기 변경 또는 숨기기
- ctrl-s/tab: 보기 전환(이미지/컨테이너)
- enter: 작업 메뉴 열기
:::


## 예시

대화형 인터페이스를 열어 실행 중인 컨테이너를 탐색하고 관리합니다

```sh
x docker fz
```

대화형 인터페이스를 열어 로컬 이미지를 보고 제거, 실행 등의 작업을 수행합니다

```sh
x docker fz img
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | 로컬 Docker 이미지를 대화형으로 탐색하고 선택하여 실행이나 제거 등의 작업을 수행합니다 |
| [x docker fz ps](#x-docker-fz-ps) | 실행 중인 컨테이너를 대화형으로 나열하고 exec, stop, inspect 같은 일반 작업 수행 |


### x docker fz img

로컬 Docker 이미지를 대화형으로 탐색하고 선택하여 실행이나 제거 등의 작업을 수행합니다


- **사용법**:

```sh
x docker fz img
```

### x docker fz ps

실행 중인 컨테이너를 대화형으로 나열하고 exec, stop, inspect 같은 일반 작업 수행


- **사용법**:

```sh
x docker fz ps
```
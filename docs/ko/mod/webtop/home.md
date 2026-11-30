---
url: /ko/mod/webtop/home.md
---
# x webtop home

webtop 컨테이너의 HOME 디렉터리 매핑 관리

## 예시

webtop 컨테이너의 HOME 디렉터리 매핑 경로를 보여주세요

```sh
x webtop home get
```

x-webtop-40000 컨테이너에 매핑된 HOME 디렉터리로 이동

```sh
x webtop home cd x-webtop-40000
```

x-webtop-40000 컨테이너의 HOME 디렉터리 매핑 삭제

```sh
x webtop home rm x-webtop-40000
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | webtop 컨테이너의 HOME 디렉터리 매핑 경로를 보여주세요 |
| [x webtop home cd](#x-webtop-home-cd) | webtop 컨테이너에 매핑된 HOME 디렉터리로 이동 |
| [x webtop home ls](#x-webtop-home-ls) | webtop 컨테이너에 매핑된 HOME 디렉터리 확인 (대화형 앱은 기본적으로 활성화됩니다) |
| [x webtop home rm](#x-webtop-home-rm) | webtop 컨테이너에서 HOME 디렉터리 매핑을 제거 |


### x webtop home get

webtop 컨테이너의 HOME 디렉터리 매핑 경로를 보여주세요


- **사용법**:

```sh
x webtop home get
```

### x webtop home cd

webtop 컨테이너에 매핑된 HOME 디렉터리로 이동


- **사용법**:

```sh
x webtop home cd <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 컨테이너 |


### x webtop home ls

webtop 컨테이너에 매핑된 HOME 디렉터리 확인 (대화형 앱은 기본적으로 활성화됩니다)


- **사용법**:

```sh
x webtop home ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--app` | 대화형 앱 활성화 |
| `--raw` | 원본 데이터 표시 |


### x webtop home rm

webtop 컨테이너에서 HOME 디렉터리 매핑을 제거


- **사용법**:

```sh
x webtop home rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 컨테이너 |

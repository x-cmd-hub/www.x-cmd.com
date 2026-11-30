---
url: /ko/mod/webtop/image.md
---
# x webtop image

webtop 이미지 관리

## 예시

모든 로컬 webtop 이미지 나열

```sh
x webtop img ls
```

webtop용 Ubuntu KDE 이미지 가져오기

```sh
x webtop img pull ubuntu-kde
```

webtop용 ubuntu-kde 이미지 삭제

```sh
x webtop img rm ubuntu-kde
```

이 스크립트는 ubuntu-kde 이미지를 다듬는 데 사용됩니다. 다듬어진 이미지는 "custom" 접미사로 식별됩니다.

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | webtop 이미지 나열 |
| [x webtop image pull](#x-webtop-image-pull) | webtop 이미지 가져오기 |
| [x webtop image rm](#x-webtop-image-rm) | webtop 이미지 제거 |
| [x webtop image refit](#x-webtop-image-refit) | webtop 이미지를 조정해야 합니다(특정 글꼴 설치 등) |


### x webtop image ls

webtop 이미지 나열


- **사용법**:

```sh
x webtop image|img ls
```

### x webtop image pull

webtop 이미지 가져오기


- **예시**:

webtop용 Ubuntu KDE 이미지 가져오기

```sh
x webtop image pull ubuntu-kde
```

- **사용법**:

```sh
x webtop image|img pull <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 이미지 |


### x webtop image rm

webtop 이미지 제거


- **예시**:

webtop용 ubuntu-kde 이미지 삭제

```sh
x webtop image rm ubuntu-kde
```

- **사용법**:

```sh
x webtop image|img rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 이미지 |


### x webtop image refit

webtop 이미지를 조정해야 합니다(특정 글꼴 설치 등)


- **예시**:

agent.sh 스크립트로 ubuntu-kde 이미지를 다듬고, 생성된 이미지에 식별용 접미사 "agent"를 붙였습니다

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **사용법**:

```sh
x webtop image|img refit <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 이미지 |
| `#2` | 사용자 지정 식별자 |

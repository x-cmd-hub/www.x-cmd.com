---
url: /ko/mod/openai/image.md
---
# x openai image

이미지 생성

## 예시

강아지 이미지를 생성합니다

```sh
x openai image create --prompt "a dog"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openai image create](#x-openai-image-create) | 프롬프트로 이미지 생성 |
| [x openai image edit](#x-openai-image-edit) | 편집되었거나 확장된 이미지를 만듭니다 |
| [x openai image variation](#x-openai-image-variation) | 주어진 이미지의 변형을 만듭니다 |


### x openai image create

프롬프트로 이미지 생성


- **예시**:

귀여운 고양이 세 마리 그림을 만듭니다

```sh
x openai image create --prompt "three lovely cats, yellow, gray, white"
```

- **사용법**:

```sh
x openai image create
```

### x openai image edit

편집되었거나 확장된 이미지를 만듭니다


- **사용법**:

```sh
x openai image edit
```

### x openai image variation

주어진 이미지의 변형을 만듭니다


- **사용법**:

```sh
x openai image variation
```
---
url: /ko/mod/ollama/cookbook-1.md
---

# x ollama - 로컬 대형 언어 모델 런타임 도구

대형 언어 모델을 로컬에서 돌려 보고 싶으신가요? Ollama가 아주 쉽게 만들어 줍니다! `x ollama`는 Ollama를 감싸서 편리한 로컬 AI 경험을 제공합니다.

## 빠른 시작

```sh
x ollama                # 대화 시작
x ollama chat llama2   # llama2와 대화
```

## 핵심 기능

### 모델 관리

```sh
x ollama list           # 내려받은 모델 나열
x ollama pull llama2   # 모델 내려받기
x ollama rm llama2     # 모델 삭제
```

### 모델 실행

```sh
x ollama run llama2    # 모델 실행
x ollama chat          # 대화 모드
x ollama generate      # 생성 모드
```

### 빠른 조작

```sh
x ollama <model> "question" # 빠른 질의응답
```

## 지원 모델

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
처음 사용할 때는 모델을 내려받아야 해 시간이 좀 걸립니다. 한 번 내려받으면 이후 사용은 매우 빠릅니다!
:::

## 활용 사례

*   로컬 AI 경험
*   개인정보에 민감한 상황(데이터가 로컬에 머무름)
*   오프라인 사용
*   개발 테스트

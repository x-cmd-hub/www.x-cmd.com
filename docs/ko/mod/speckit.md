---
url: /ko/mod/speckit.md
---
# x speckit

Spec Kit을 위한 확장 모듈로, 핵심 구성 요소인 Specify CLI(명령: specify)를 빠르게 설치하고 사용할 수 있도록 설계되었습니다.

Spec Kit은 사양 기반 개발을 위한 도구로, 개발자와 AI 도구가 "요구사항 → 계획 → 작업 → 구현" 워크플로를 표준화하도록 안내합니다.

이 방법은 "감각에 의존한 프로그래밍"의 불확실성을 제거하고, 개발 프로세스의 모든 단계를 처음 설정한 목표에 빈틈없이 맞춰서, 매우 예측 가능하고 품질 높은 결과를 달성하도록 합니다.

## 예시

현재 디렉터리에서 초기화 (대화형 AI 선택)

```sh
x speckit init
```

Claude 어시스턴트로 초기화

```sh
x speckit init my-project --ai claude
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x speckit init](/ko/mod/speckit/init.md) | 최신 템플릿에서 새로운 Specify 프로젝트를 초기화합니다 (`x speckit specify init`와 동일) |
| [x speckit check](/ko/mod/speckit/check.md) | 필요한 도구가 모두 설치되었는지 확인 |
| [x speckit specify](/ko/mod/speckit/specify.md) | specify 명령 사용 |

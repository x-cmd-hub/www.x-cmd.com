---
url: /ko/mod/tldr/cookbook-2.md
---

# AI 시대의 TLDR

요즘은 큰 언어 모델(LLM)로 명령어를 조회하고 생성하는 방법이 꽤 많습니다.

예를 들어 x-cmd 가 제공하는 [co 모듈 `alias ,=co`)](/ko/mod/co.md) 나 [`@gemini`](/ko/mod/gemini.md) 은 스마트한 명령어를 만들어 줄 수 있습니다:

```bash
, gitlab 저장소 만들기
```

```bash
@gemini gitlab 저장소 만들기
```

## LLM 환각 피하기: TLDR 와 합쳐 신뢰성 확보하기

어떤 틈새 영역이거나 복잡한 명령어에서는 LLM 이 잘못되거나 "환각" 같은 명령어를 만들어 낼 수 있습니다. 이런 경우에는 권위 있는 TLDR 콘텐츠를 보조 지식으로 LLM 에 제공해, 생성 결과의 정확도를 높일 수 있습니다.

```bash
x tldr gh-issue | @gemini -p "create all issues labeled beginner"
```

## 지식 베이스로 활용: 관련 명령어를 빠르게 걸러내고 이해하기

TLDR 은 훌륭한 명령어 지식 베이스이기도 합니다. 퍼지 검색으로 관련 명령어를 빠르게 걸러내고 이해할 수 있습니다:

```bash
x tldr fz
```

## 검색 엔진으로 퍼지 검색 강화하기

검색 엔진과 조합해 퍼지 검색 경험을 한층 더 개선할 수도 있습니다:

```bash
x tldr bing
```

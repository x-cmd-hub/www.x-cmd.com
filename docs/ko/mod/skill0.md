---
url: /ko/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0는 제로 스킬로 설계된 특수한 종류의 스킬입니다.

최고의 관행과 데이터/행동 규약(예: rule, score) 등을 포함해 여러 영역에 걸친 메타 지식을 집계합니다.

정보 밀도를 낮추고, 현재 환경에 따라 LLM이 도구를 사용해 공식 문서, 네트워크, 스킬 커뮤니티에서 실시간으로(예: x rfc, x cve, x wkp, agent-browser) 정보를 얻고, 이해를 바탕으로 실행하며, 가장 적합한 개인화된 스킬 집합과 기억을 형성하도록 독려합니다.


::: tip 일반 skill 은 최신 운영 가이드, 데이터, 지식, 방법론을 제공한다(내용은 풍부하지만 항상 갱신되는 것은 아니다).
Skill0 는 여러 영역의 메타 지식(최고의 관행 + 데이터/행동 규약, 예: rule, score)을 집계하며, 의도적으로 덜 담고(설계상) LLM 이 적절한 도구(x wkp / x rfc / x cve, 브라우저, 검색 엔진 등)를 사용해 최신 지식과 현재 환경에 가장 적합한 실무를 가져오도록 독려한다.
:::

::: tip LLM 은 훈련 데이터, 방법론, 사고 사슬을 계속 갱신하지만, 데이터 환각에는 해법이 없습니다 — 무손실 압축을 기대할 수는 없습니다. 커뮤니티 및 개인 skill 은 오래되었거나 보안 문제가 있을 수 있습니다.
아이디어: LLM 이 계속 갱신되는 능력을 활용해 외부 skill 을 읽고, 이해한 후 현재 환경에 맞추어 1차 문서 데이터와 형식 논리로 검증하며, 자신에게 맞는 skill 집합과 기억을 형성하게 합니다.
:::


## 예시

모든 sub-skill 나열.

```sh
x skill0 ls
```

후속 처리를 위한 TSV 출력.

```sh
x skill0 ls --tsv
```

ccal의 SKILL.md 경로로 해석.

```sh
x skill0 which ccal
```

bucket/slug 형식으로.

```sh
x skill0 which data/ccal
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x skill0 ls](/ko/mod/skill0/ls.md) | skill0 카탈로그 나열. TTY에서는 표, 파이프에서는 TSV. |
| [x skill0 which](/ko/mod/skill0/which.md) | sub-skill 이름을 절대 경로로 해석. |

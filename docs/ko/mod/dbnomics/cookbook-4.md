---
url: /ko/mod/dbnomics/cookbook-4.md
---

# Codex — 논문용 IMF WEO 데이터 가져오기

경제 논문을 쓰다 보면 차트용 IMF WEO 데이터가 필요합니다. 예전에는 IMF 웹사이트에서 데이터셋을 찾아 계정을 만들고 CSV 를 내려받은 다음 Python 이나 Excel 로 차트를 그려야 했습니다. 알맞은 데이터셋을 찾는 것만으로 몇 시간이 걸릴 때도 있습니다.

이제는 Codex 에 필요한 것을 말하기만 하면, `x dbnomics` 가 직접 처리합니다.

## 빠른 시작

```bash
x dbnomics 로 IMF WEO 미국 GDP 성장률 데이터를 찾아줘 — 과제 논문용 시계열 차트가 필요해
```

Codex 는 별칭 `imf.us.gdp` 로 IMF WEO 미국 GDP 성장률 데이터를 바로 찾아내고, 학술 기준에 맞는 시계열 선 그래프를 만들어 Stata, R, Python 으로 가져올 수 있게 CSV 파일로 출력합니다.

## 자주 묻는 질문

### Q: IMF WEO 동적 별칭은 어떻게 쓰나요?

형식은 `imf.<country code>.<indicator suffix>` 입니다:

- `imf.us.gdp` — 미국 GDP(USD)
- `imf.us.gdp.growth` — 미국 GDP 성장률(% 변화)
- `imf.us.gdp.ppp` — 미국 PPP GDP
- `imf.cn.gdp.growth` — 중국 GDP 성장률

모든 지표 접미사 확인: `x dbnomics code weoseries`

자주 쓰는 지표 접미사:
- `gdp` — GDP(USD)
- `gdp.growth` — GDP 성장률(%)
- `cpi` — CPI
- `inflation` — 인플레이션율
- `unemployment` — 실업률

### Q: 만들어진 차트가 학술 기준을 만족하나요?

네. 차트에는 축 라벨, 범례, 데이터 출처 인용이 포함됩니다. Codex 에 "논문용"이라고 말하면 학술 기준에 맞춰 생성합니다. IMF WEO 데이터 단위 표기: persons(백만 명), us_dollars(십억 달러), pcent_change(% 변화).

### Q: 어떤 통계 소프트웨어가 이 데이터를 가져올 수 있나요?

CSV 파일은 다음으로 바로 가져올 수 있습니다:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: 바로 열기

### Q: 인용은 어떻게 쓰나요?

권장 인용 형식: "Source: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, accessed via DBnomics platform." Codex 가 만든 데이터 파일에는 완전한 출처 정보가 들어 있습니다.

### Q: 패널 분석용 다국 데이터가 필요하다면 어떻게 하나요?

Codex 에 "2000년부터 2023년까지 중국, 인도, 브라질, 러시아, 남아공의 GDP 성장률 데이터가 필요해" 라고 말하면 Codex 가 데이터를 가져와 패널 형식으로 출력합니다.

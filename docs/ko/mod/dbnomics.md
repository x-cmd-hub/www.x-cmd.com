---
url: /ko/mod/dbnomics.md
---
# x dbnomics

DBnomics는 세계 최대 경제 데이터 애그리게이터 중 하나로, IMF, 세계은행, ECB 등의 무료 데이터를 제공합니다.

이 모듈은 DBnomics Web API(v22)를 위한 x-cmd의 경량 CLI 래퍼입니다.


::: tip 인증이 필요하지 않습니다. 모든 API 요청은 x ccmd를 통해 1시간 동안 캐시됩니다.
문서: https://api.db.nomics.world/v22
:::

::: tip 권장 탐색 경로:
1. x dbnomics alias — 사전 정의된 별칭 확인 (us.cpi, bis.eur 등)
2. x dbnomics search &lt;keyword&gt; — 데이터셋 전체 텍스트 검색
3. x dbnomics provider — 데이터 제공자 둘러보기
4. x dbnomics dataset &lt;provider&gt; — 특정 데이터셋 둘러보기
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — 시리즈 목록 보기
:::

::: tip 전체 series ID를 찾는 방법:
1. x dbnomics provider — provider_code 찾기 (예: IMF, BIS)
2. x dbnomics dataset &lt;provider&gt; — dataset_code 찾기 (예: WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — series_code 찾기

전체 ID 형식: provider_code/dataset_code/series_code
:::

::: tip
data 하위 명령은 단일 시리즈만 지원합니다. 여러 시리즈 정렬 출력에는 align을 사용하세요.
:::

::: tip IMF WEO 단위 참고: persons = 백만, us_dollars = 십억, pcent_change = 퍼센트 변화.
DBnomics API는 규모 정보를 제공하지 않으므로 각 데이터 소스의 공식 문서를 참조하세요.
:::

::: tip IMF WEO 동적 별칭 — imf.&lt;cc&gt;.&lt;suffix&gt;
예: imf.th.gdp (태국 GDP), imf.kr.cpi (한국 CPI), imf.cn.gdp.growth (중국 GDP 성장률)

국가 코드: x dbnomics code region2

지표 접미사: x dbnomics code weoseries
:::

::: tip IMF WEO 경제 그룹 동적 별칭 — imf.&lt;group&gt;.&lt;suffix&gt;
예: imf.eu.gdp (EU GDP), imf.g7.gdp.growth (G7 성장률), imf.asean.ppp (ASEAN PPP)

그룹: eu (EU), euro (유로존), g7, asean, world, advanced, emerging, latam, mideast, devasia, africa, deveur

전체 목록: x dbnomics code weoagg
:::

::: tip BIS 환율 동적 별칭 — bis.&lt;currency&gt; (월간, USD 기준)
예: bis.eur (유로), bis.cny (CNY), bis.jpy (JPY)

통화 코드: x dbnomics code currency
:::

::: tip BIS 중앙은행 정책금리 동적 별칭 — bis.rate.&lt;cc&gt; (월간 정책금리)
예: bis.rate.us (Fed), bis.rate.eu (ECB), bis.rate.jp (BOJ)

국가 코드: x dbnomics code cbpol
:::

::: tip 사전 정의된 별칭 (bls.cpi, fed.10y, wb.gold 등)은 x dbnomics alias가 관리합니다.
/가 없는 ID는 먼저 동적 패턴과, 그다음 사전 정의된 별칭 표와 대조됩니다.
:::

::: tip gov.* 지표는 절대값과 비율을 구분합니다: gov.revenue는 현지 통화, gov.revenue.gdp는 GDP 대비 %입니다.
ppp.share는 해당국의 세계 GDP 점유율(PPP 기준)입니다.
:::


## 예시

중국 GDP 성장률 가져오기 (IMF WEO 연간)

```sh
x dbnomics data imf.cn.gdp.growth
```

미국 구매력 기준 GDP 가져오기

```sh
x dbnomics data imf.us.ppp
```

미국 정부부채 가져오기 (GDP 대비 %)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

미국 정부 수입 가져오기 (GDP 대비 %)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

미국 근원 인플레이션 가져오기 (식품·에너지 제외)

```sh
x dbnomics data imf.us.core.inflation
```

미국 산출 갭 가져오기 (잠재 GDP 대비 %)

```sh
x dbnomics data imf.us.output.gap
```

일본 고용 가져오기 (백만 명)

```sh
x dbnomics data imf.jp.employment
```

한국 국민저축률 가져오기 (GDP 대비 %)

```sh
x dbnomics data imf.kr.savings
```

독일 경상수지 가져오기 (GDP 대비 %)

```sh
x dbnomics data imf.de.ca
```

중국 세계 GDP 점유율 가져오기 (PPP 기준)

```sh
x dbnomics data imf.cn.ppp.share
```

미국 GDP 디플레이터 가져오기

```sh
x dbnomics data imf.us.gdp.deflator
```

일본 정부 순부채 가져오기 (GDP 대비 %)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

EU GDP 성장률 가져오기

```sh
x dbnomics data imf.eu.gdp.growth
```

G7 인플레이션율 가져오기

```sh
x dbnomics data imf.g7.inflation
```

미국 CPI 가져오기 (BLS 월간)

```sh
x dbnomics data bls.cpi
```

EUR/USD 환율 가져오기

```sh
x dbnomics data bis.eur
```

연준 정책금리 가져오기

```sh
x dbnomics data bis.rate.us
```

금 가격 가져오기 (WB 연간)

```sh
x dbnomics data wb.gold
```

미국/독일/일본 CPI 비교 (IMF WEO 연간)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

미국 재정 수입·지출·순대여 비교 (GDP 대비 %)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

미국 국채 수익률 곡선 비교

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

중국/미국/일본 PPP GDP 비교 (구매력 평형 기준)

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

사전 정의된 모든 별칭 나열

```sh
x dbnomics alias
```

IMF WEO 지표 접미사 모두 나열

```sh
x dbnomics code weoseries
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dbnomics provider](/ko/mod/dbnomics/provider.md) | 데이터 제공자 조회 |
| [x dbnomics dataset](/ko/mod/dbnomics/dataset.md) | 데이터셋 조회 |
| [x dbnomics series](/ko/mod/dbnomics/series.md) | 시계열 조회 |
| [x dbnomics search](/ko/mod/dbnomics/search.md) | 데이터셋 전문 검색 |
| [x dbnomics lastupdate](/ko/mod/dbnomics/lastupdate.md) | 최근 업데이트된 데이터셋과 제공자 목록 |
| [x dbnomics index](/ko/mod/dbnomics/index.md) | 로컬 데이터셋 색인 생성 및 조회 |
| [x dbnomics alias](/ko/mod/dbnomics/alias.md) | 미리 정의된 지표 별칭 표 보기 |
| [x dbnomics data](/ko/mod/dbnomics/data.md) | 단일 시계열의 관측값 직접 가져오기 |
| [x dbnomics align](/ko/mod/dbnomics/align.md) | 여러 시계열을 단일 시간축으로 정렬하여 가져오기 |
| [x dbnomics code](/ko/mod/dbnomics/code.md) | 동적 별칭 생성을 위한 코드 참조표 보기. 자세히: x dbnomics code --help |

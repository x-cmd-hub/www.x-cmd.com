---
url: /ko/mod/dbnomics/data.md
---
# x dbnomics data

단일 시계열의 관측값 직접 가져오기


::: tip
단일 시계열만 지원됩니다. 여러 개는 align을 사용하세요.
:::

::: tip
형식 플래그가 없으면 대화형 터미널에서 csv app가 열리고, 파이프나 리디렉션에서는 TSV를 출력합니다.
:::

::: tip
별칭: / 가 없는 ID는 먼저 동적 패턴과, 그다음 별칭 표와 일치합니다. x dbnomics --help 참조
:::


## 예시

중국 GDP 성장률 가져오기; 대화형 터미널에서는 csv app가 열리고 파이프 시 TSV를 출력합니다

```sh
x dbnomics data imf.cn.gdp.growth
```

CSV 형식: 미국 GDP, 데이터베이스 가져오기, 스프레드시트 또는 스크립트에 적합

```sh
x dbnomics data --csv imf.us.gdp
```

TSV 형식: 태국 GDP 성장률, awk/grep 파이프 처리에 적합

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

JSON 형식: 인도 1인당 GDP, 프로그래밍용 전체 API 응답

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] 한국 실업률

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] 일본 인플레이션율

```sh
x dbnomics data imf.jp.inflation
```

[IMF] 미국 근원 인플레이션(식품·에너지 제외)

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] 미국 산출 격차

```sh
x dbnomics data imf.us.output.gap
```

[IMF] 미국 정부부채 (GDP 대비 %)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] 일본 정부수입 (GDP 대비 %)

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] 독일 정부지출 (GDP 대비 %)

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] 미국 정부 순차입 (GDP 대비 %)

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] 미국 고용 (백만 명)

```sh
x dbnomics data imf.us.employment
```

[IMF] 중국 인구(백만)

```sh
x dbnomics data imf.cn.population
```

[IMF] 일본 국민저축률(% GDP)

```sh
x dbnomics data imf.jp.savings
```

[IMF] 한국 투자율(% GDP)

```sh
x dbnomics data imf.kr.investment
```

[IMF] 독일 경상수지(% GDP)

```sh
x dbnomics data imf.de.ca
```

[IMF] 미국 수출 증가율

```sh
x dbnomics data imf.us.exports
```

[IMF] 중국 수입 증가율

```sh
x dbnomics data imf.cn.imports
```

[IMF] 미국 상품 수출 증가율

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] 미국 GDP 디플레이터

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] 중국의 세계 GDP 점유율(PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] 미국1인당 실질 PPP GDP(2017년 국제 달러)

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] 미국 정부 순부채(% GDP)

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] 미국 재정수지(% GDP)

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] 미국 근원 CPI 지수 수준

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] EUR/USD 환율

```sh
x dbnomics data bis.eur
```

[BIS FX] CNY/USD 환율

```sh
x dbnomics data bis.cny
```

[BIS Rate] 미국 연준 정책금리

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] ECB 정책금리

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] 일본은행 정책금리

```sh
x dbnomics data bis.rate.jp
```

[BLS] 미국 CPI 월간

```sh
x dbnomics data bls.cpi
```

[BLS] 미국 실업률 월간

```sh
x dbnomics data bls.unemployment
```

[BLS] 미국 비농업 고용 월간

```sh
x dbnomics data bls.payrolls
```

[FED] 미국 10년 국채 수익률

```sh
x dbnomics data fed.10y
```

[FED] 미국 2년 국채 수익률

```sh
x dbnomics data fed.2y
```

[WB] 금 가격 연간

```sh
x dbnomics data wb.gold
```

[WB] 원유 가격 연간

```sh
x dbnomics data wb.oil
```

[WB] 구리 가격 연간

```sh
x dbnomics data wb.copper
```

[전체 ID] 한국 GDP

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## 사용법

```sh
x dbnomics data [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 시계열 ID 또는 별칭(단일 시계열만) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | CSV 형식으로 출력 |
| `--tsv` | TSV 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
| `--raw` | 원본 API JSON 응답 |
| `--limit` | 반환할 관측치 수 |
| `--offset` | 건너뛸 관측치 수 |

---
url: /ko/mod/dbnomics/align.md
---
# x dbnomics align

여러 시계열을 단일 시간축으로 정렬하여 가져오기


::: tip
형식 플래그가 없으면 대화형 터미널에서 csv app가 열리고, 파이프나 리디렉션 시 TSV로 출력됩니다.
:::

::: tip
내부에서 JSON API(align_periods=1)를 사용해 정확히 맞추고, 결측값은 null로 채웁니다.
:::

::: tip
같은 provider, 같은 frequency의 시계열은 함께 맞춰서 null이 과도하게 생기는 것을 피하세요.
:::

::: tip
별칭과 전체 ID 조회 방법은 x dbnomics --help 참고
:::


## 예시

미국/독일/일본 CPI 비교; 대화형 터미널에서 csv app가 열리고, 파이프 시 TSV 출력

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

CSV 형식: 미국/중국 GDP 비교, 데이터베이스 가져오기, 스프레드시트 또는 스크립트 처리에 적합

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

TSV 형식: 미국 국채 수익률 곡선 비교, awk/grep 파이프 처리에 적합

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

JSON 형식: 미국/중국/독일 CPI 비교, 전체 API 응답으로 프로그램 처리 가능

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

미국 CPI 대 PPI 비교 (BLS 월간)

```sh
x dbnomics align bls.cpi bls.ppi
```

중국/독일/일본 GDP 성장률 비교 (IMF 연간)

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

중국/인도/베트남 GDP 성장률 비교(신흥 아시아)

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

미국 정부 수입과 지출 비교(% GDP)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

미국/일본/독일 정부부채 비교(% GDP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

미국/중국/인도 PPP GDP 비교

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

미국/싱가포르/한국 1인당 PPP GDP 비교

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

연준/ECB/일본은행 정책금리 비교

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

미국/독일/프랑스 실업률 비교

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

미국/일본/독일 국민저축률 비교(% GDP)

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

미국과 독일 근원 물가상승률 비교

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

미국/독일/일본 경상수지 비교(% GDP)

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

미국/중국/인도의 세계 GDP 점유율 비교 (PPP)

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

미국 정부총부채와 순부채 비교 (GDP 대비)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

미국 재화 수출 및 수입 증가율 비교

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

EUR/CNY/JPY 환율 추세 비교

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

금/원유/구리 가격 추세 비교

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

EU/미국/ASEAN GDP 성장률 비교

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

선진국과 신흥국 물가상승률 비교

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

EU/미국/유로존 실업률 비교

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

필립스 곡선: 미국 물가상승률과 실업률

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

오큰의 법칙: 미국 GDP 성장률과 실업률

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

BRICS 성장: 중국/브라질/인도/러시아 GDP 성장률

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

베버리지 곡선: 미국 실업률과 구인자리 수

```sh
x dbnomics align bls.unemployment bls.jolts
```

재정의 지속가능성: 미국 부채/수입/지출 (GDP 대비)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

국가부채: 이탈리아/그리스/스페인/독일 정부부채 (GDP 대비)

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

S-I 잔액: 미국 저축과 투자 (GDP 대비)

```sh
x dbnomics align imf.us.savings imf.us.investment
```

무역 동향: 미국 수출과 수입 증가율

```sh
x dbnomics align imf.us.exports imf.us.imports
```

수출 경쟁력: 독일/중국/일본 수출 증가율

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

투자주도 성장: 한국의 GDP 성장률과 투자율

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

기간 프리미엄: 미국 10년물과 30년물 국채 스프레드

```sh
x dbnomics align fed.10y fed.30y
```

세계 경제 지형: 중국/미국/EU/일본의 세계 GDP 점유율 (IMF PPP)

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

대서양 노동시장: 미국/영국/프랑스 실업률

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

글로벌 불균형: 미국/중국/독일/일본 경상수지

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

귀금속: 금과 은 가격 추세

```sh
x dbnomics align wb.gold wb.silver
```

원자재 사이클: 원유와 구리 가격 (경기 사이클 바로미터)

```sh
x dbnomics align wb.oil wb.copper
```

미국 vs 세계: 미국과 세계 GDP 성장률

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

신흥국 물가상승률: 라틴아메리카/중동/아프리카

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

지출 기준 GDP: 독일의 소비/투자/수출/수입을 스프레드시트용 CSV로 (Eurostat 연간)

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

생산 기준 GDP: 독일의 산업별 부가가치를 스프레드시트용 CSV로 (농업/산업/건설/서비스, Eurostat 연간)

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

지출 기준 GDP: 미국 GDP와 소비를 스프레드시트용 CSV로 (OECD 연간, USD)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

지출 기준 GDP: 중국 GDP와 소비를 스프레드시트용 CSV로 (OECD 연간, CNY)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

지출 기준 GDP: 중국의 소비/투자/수출/수입의 GDP 대비 비율을 CSV로 (UNCTAD 연간)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

지출 기준 GDP: 일본의 소비/투자/수출/수입의 GDP 대비 비율을 CSV로 (UNCTAD 연간)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

지출 기준 GDP: 유럽의 소비/투자/수출/수입의 GDP 대비 비율을 CSV로 (UNCTAD 연간)

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

지출 기준 GDP: 미국의 소비/투자/수출/수입의 GDP 대비 비율을 CSV로 (UNCTAD 연간)

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

생산 기준 GDP: 중국의 광업/서비스/농업/기타의 GDP 대비 비율을 CSV로 (UNCTAD 연간, 합계=100%)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

생산 기준 GDP: 프랑스의 제조업/서비스/농업/기타의 GDP 대비 비율을 CSV로 (UNCTAD 연간, 합계=100%)

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

생산 기준 GDP: 미국의 제조업/서비스/농업/기타의 GDP 대비 비율을 CSV로 (UNCTAD 연간, 합계=100%)

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

생산 기준 GDP: 일본의 제조업/서비스/농업/기타의 GDP 대비 비율을 CSV로 (UNCTAD 연간, 합계=100%)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

생산 기준 GDP: 독일의 제조업/서비스/농업/기타의 GDP 대비 비율을 CSV로 (UNCTAD 연간, 합계=100%)

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## 사용법

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첫 번째 계열 ID 또는 별칭 |
| `#2` | 두 번째 계열 ID 또는 별칭 |
| `#n` | 추가 계열 ID 또는 별칭(같은 제공자·주기가 권장됨) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | CSV 형식으로 출력 (기본값) |
| `--tsv` | TSV 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
| `--raw` | API 원시 JSON 응답 |
| `--limit` | 반환할 관측치 수 |
| `--offset` | 건너뛸 관측치 수 |

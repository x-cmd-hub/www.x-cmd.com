---
url: /ko/mod/dbnomics/cookbook-2.md
---

# x dbnomics: 데이터 찾기와 정리를 명령 한 줄로 압축하기

미국 인플레이션이 실제로 식어가는 중인지, 고용 시장이 약해지는 중인지 알아내고 싶다고 합시다. 필요한 건 네 가지 데이터입니다: CPI, 실업률, 구인 건수, 그리고 10년물 국채 수익률.

네 가지 데이터, 네 개의 웹사이트, 네 가지 형식입니다. 일부는 월간이고 일부는 연간입니다. 결국 엑셀에서 VLOOKUP 을 요령해서 같은 시간축 위에 올려놓는게 됩니다. 데이터 준비만으로 반 시간이 넘게 걸립니다.

x dbnomics 는 `align` 명령 하나로 이 문제를 해결합니다 — 한 번에 전부 가져와 시간축을 자동으로 맞추고, 빈도가 달라도 결측값을 채워줍니다. 예전에 40분 걸리던 데이터 정리가 이제 30초면 끝납니다.

## 빠른 시작

```bash
# 지표 하나 조회
x dbnomics data bls.cpi --csv

# 여러 지표 정렬
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# 파일로 저장
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## 자주 묻는 질문

### Q: align 과 data 의 차이는 무엇인가요?

`data` 는 시리즈 하나를 가져옵니다. `align` 은 여러 시리즈를 동시에 가져와 시간축을 자동으로 정렬합니다 — 데이터 소스마다 시간 단위(월간, 분기, 연간)가 달라도 서버가 자동으로 통일하고 결측값을 채웁니다. 비교 분석에는 `align` 을 쓰세요.

### Q: 서로 다른 웹사이트의 데이터 빈도가 다르면 어떻게 하나요?

align 이 자동으로 처리합니다. 예를 들어 BLS CPI 는 월간이고 WB 금 가격은 연간인데, 정렬 후에는 모두 월간으로 통일되고 연간 데이터가 없는 달은 null 로 채워집니다.

### Q: 바로 쓸 수 있는 별칭은 무엇이 있나요?

인플레이션(`bls.cpi`, `imf.us.inflation`), 성장률(`imf.cn.gdp.growth`), 고용(`bls.unemployment`, `bls.payrolls`), 금리(`fed.10y`, `bis.rate.us`), 환율(`bis.eur`, `bis.cny`), 원자재(`wb.gold`, `wb.oil`), 재정(`imf.us.gov.debt.gdp`). 전체 목록은 `x dbnomics alias` 로 확인하세요.

### Q: 예약 실행도 가능한가요?

가능합니다. `align` 명령을 crontab 에 넣어 주기적으로 실행하고, 결과를 고정 경로에 저장한 다음 Excel 이나 Python 스크립트와 짝지어 차트를 자동 생성할 수 있습니다.

### Q: 필요한 데이터를 어떻게 찾나요?

`x dbnomics search "GDP"` 로 전문 검색 → `x dbnomics dataset ECB` 로 데이터셋 둘러보기 → `x dbnomics series ECB MIR` 로 특정 시리즈 확인 → 쓸 만한 ID 를 찾으면 스크립트에 추가하면 됩니다.

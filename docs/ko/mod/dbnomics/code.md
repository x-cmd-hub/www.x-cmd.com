---
url: /ko/mod/dbnomics/code.md
---
# x dbnomics code

동적 별칭 생성을 위한 코드 참조표 보기. 자세히: x dbnomics code --help

## 예시

국가 코드 (2자리 → IMF WEO 3자리, imf.&lt;cc&gt;.* 별칭용)

```sh
x dbnomics code region2
```

IMF WEO 지표 접미사 (imf.*.&lt;suffix&gt; 별칭용)

```sh
x dbnomics code weoseries
```

통화 코드 (ISO 4217 → BIS 페어, bis.&lt;currency&gt; 별칭용)

```sh
x dbnomics code currency
```

중앙은행 금리 국가 코드 (bis.rate.&lt;cc&gt; 별칭용)

```sh
x dbnomics code cbpol
```

경제 그룹 코드 (imf.&lt;group&gt;.* 별칭용, 예: eu, g7, asean)

```sh
x dbnomics code weoagg
```

## 사용법

```sh
x dbnomics code <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 코드표 이름 (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |

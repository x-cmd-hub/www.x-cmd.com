---
url: /ko/mod/arp/cookbook-1.md
---

# x arp - ARP 캐시 테이블 정보 보기

`x arp` 모듈은 로컬 시스템의 ARP 캐시 테이블 정보를 보여 줍니다. 인터랙티브 TUI 애플리케이션, CSV, TSV 등 여러 출력 형식을 지원하므로, ARP 테이블 데이터를 서로 다른 방식으로 살펴보고 분석할 수 있습니다.

## 빠른 시작

가장 간단한 사용법은 `x arp` 명령어를 그대로 실행하는 것입니다.

```bash
x arp
```

::: tip
이 명령은 `x arp --auto` 와 같습니다. 시스템이 stdout 이 터미널(tty)에 연결되어 있는지를 자동으로 판단해 출력 모드를 고릅니다. 연결되어 있으면 인터랙티브 TUI 애플리케이션(`--app`)을 띄우고, 그렇지 않으면 TSV 형식(`--tsv`)으로 출력합니다.
:::

## 출력 형식 옵션

`x arp` 는 다양한 출력 형식 옵션을 제공합니다.

:::: ul
::: li **`--app` (interactive TUI)**
stdout 이 터미널일 때 ARP 테이블을 TUI 로 보여 줍니다. 이 경우 기본값입니다.
:::
::: li **`--tsv` / `-t`**
스프레드시트나 스크립트에 쓸 수 있게 TSV 로 출력합니다. 헤더는 `ip, mac, if, suspicious, scope, type, vendor` 입니다.
:::
::: li **`--csv` / `-c`**
TSV 와 같지만 쉼표로 구분합니다.
:::
::: li **`--raw` / `-r`**
원본 ARP 데이터를 그대로 출력합니다.
:::
::::

## 고급 옵션

기본 출력 형식 옵션 외에도 `x arp` 는 몇 가지 고급 옵션을 더 제공합니다.

:::: ul
::: li **`--all` / `-a`**
`incomplete` 상태인 MAC 행까지 포함해 모든 항목을 나열합니다(기본값에서는 일부가 숨겨질 수 있습니다).
:::
::: li **`--no-vendor` / `-n`**
벤더 조회를 건너뛰어 출력이 더 조용하고 빨라집니다.
:::
::::

## 예시

`x arp` 명령어 사용 예시입니다.

:::: ul
::: li **인터랙티브 TUI 모드로 ARP 테이블 보기**

```bash
x arp --app
```
:::
::: li **TSV 형식으로 ARP 테이블 출력하기**

```bash
x arp --tsv
```
:::
::: li **모든 항목을 포함한 CSV 형식으로 ARP 테이블 출력하기**

```bash
x arp --csv --all
```
:::
::: li **벤더 정보 없는 raw 형식으로 ARP 테이블 출력하기**

```bash
x arp --raw --no-vendor
```
:::
::::

## 더 알아보기

자세한 내용은 [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) 를 방문해 보세요.

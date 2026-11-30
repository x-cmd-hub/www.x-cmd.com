---
url: /ko/mod/mankier/cookbook-1.md
---

# x mankier - ManKier 매뉴얼 페이지 검색 및 둘러보기 도구

`x mankier`는 ManKier의 매뉴얼 페이지를 검색하고 둘러보기 위한 명령줄 도구입니다. ManKier는 방대한 Unix 명령어 매뉴얼 페이지를 제공하며, `x mankier`를 쓰면 이 정보에 편리하게 접근하고 활용할 수 있습니다.

## 명령어 설명 보기

`explain` 또는 `e` 명령어로 셸 명령어를 설명합니다:

```bash
x mankier explain ls -l
```

이렇게 하면 `ls -l` 명령어에 대한 설명이 반환됩니다.

## 매뉴얼 페이지 검색하기

`query` 또는 `q` 명령어로 매뉴얼 페이지를 검색합니다:

```bash
x mankier query grep
```

"grep"을 포함한 모든 매뉴얼 페이지를 검색합니다. `-j`, `-c`, `-y` 파라미터를 쓰면 각각 JSON, CSV, YAML 형식으로 결과를 출력할 수 있습니다. `--app` 파라미터는 결과를 인터랙티브 인터페이스로 보여 줍니다.

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## 매뉴얼 페이지 상세 정보 얻기

`page` 명령어로 특정 매뉴얼 페이지의 상세 정보를 얻습니다:

```bash
x mankier page grep.1
```

이렇게 하면 `grep` 명령어의 매뉴얼 페이지 내용이 반환됩니다. 마찬가지로 `-j`와 `-y` 파라미터로 출력 형식을 제어할 수 있습니다.

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## 매뉴얼 페이지 섹션 내용 얻기

`section` 명령어로 매뉴얼 페이지의 특정 섹션 내용을 가져옵니다:

```bash
x mankier section grep.1 NAME
```

이렇게 하면 `grep` 명령어 매뉴얼 페이지의 "NAME" 섹션 내용이 반환됩니다. `--json`과 `--txt` 파라미터가 출력 형식을 제어합니다.

## 매뉴얼 페이지 참조 정보 얻기

`ref` 명령어로 지정한 매뉴얼 페이지로 들어오고 나가는 모든 링크를 가져옵니다:

```bash
x mankier ref grep.1
```

이렇게 하면 `grep.1` 매뉴얼 페이지와 관련된 모든 링크 정보가 반환됩니다. `-j` 파라미터로 출력 형식을 제어할 수 있습니다.

## DuckDuckGo로 검색하기

`ddgo` 또는 `:` 명령어를 DuckDuckGo와 함께 써서 ManKier 웹사이트의 정보를 검색합니다:

```bash
x mankier : awk
```

이렇게 하면 DuckDuckGo로 ManKier 웹사이트에서 "awk" 관련 정보를 검색합니다.

::: tip
ManKier는 풍부한 Unix 명령어 매뉴얼 페이지를 제공하며, Linux/Unix 명령어를 배우기에 훌륭한 자원입니다
:::

## 더 알아보기

더 자세한 정보는 [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier)를 방문해 보세요

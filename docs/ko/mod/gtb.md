---
url: /ko/mod/gtb.md
---
# x gtb

거턴베르크 프로젝트에서 책을 검색하고 둘러본다. 거턴베르크 프로젝트에 대한 정보는 https://www.gutenberg.org/ 에서 확인하세요

## 예시

예시: 이용 가능한 모든 책 목록 보기

```sh
x gtb
```

예시: Dumas의 책을 검색

```sh
x gtb search Dumas
```

예시: 대화형 UI로 Shakespeare 검색

```sh
x gtb search Shakespeare --app
```

예시: ID 100인 책을 대화형으로 둘러본다

```sh
x gtb show 100
```

예시: ID 100인 책의 원문을 가져온다

```sh
x gtb txt 100
```

예시: ID 100인 책을 브라우저로 연다

```sh
x gtb open 100
```

예시: DDGo로 dumas 검색

```sh
x gtb : dumas
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gtb search](/ko/mod/gtb/search.md) | 특정 조건에 맞는 책을 검색 |
| [x gtb meta](/ko/mod/gtb/meta.md) | 책 데이터 위치를 확인하고 모든 책 목록 보기 |
| [x gtb ddgo](/ko/mod/gtb/ddgo.md) | DuckDuckGo로 정보 검색 |
| [x gtb txt](/ko/mod/gtb/txt.md) | 책의 원문을 가져온다 |
| [x gtb show](/ko/mod/gtb/show.md) | 책 내용을 대화형으로 둘러본다 |
| [x gtb open](/ko/mod/gtb/open.md) | 검색 결과를 기본 브라우저로 열기 |

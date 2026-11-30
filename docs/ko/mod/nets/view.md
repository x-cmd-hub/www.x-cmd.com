---
url: /ko/mod/nets/view.md
---
# x nets view

지정된 테이블의 자세한 정보를 표시하며, 대화형 선택 또는 테이블 이름 직접 지정을 지원합니다

## 예시

대화형 모드를 시작하고 표시할 테이블 선택

```sh
x nets view
```

'internet' 테이블(TCP/UDP 연결) 정보 보기

```sh
x nets view internet
```

'route' 테이블 정보를 TSV 형식으로 출력

```sh
x nets view --tsv route
```

## 사용법

```sh
x nets view|v <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 테이블 이름 |

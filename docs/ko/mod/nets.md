---
url: /ko/mod/nets.md
---
# x nets

nets 는 `netstat` 명령을 위해 설계된 확장 모듈로, 네트워크 통계를 더 직관적으로 표시하는 방법을 제공하는 것을 목표로 합니다.

대화형 모드, 다양한 출력 형식, 유연한 필터링 기능을 지원하여 네트워크 상태 확인과 분석을 훨씬 쉽게 만듭니다.

## 예시

대화형 모드를 시작하고 표시할 테이블 선택 ('x nets view' 와 동일)

```sh
x nets
```

모든 테이블의 데이터를 업데이트

```sh
x nets update
```

'internet' 테이블(TCP/UDP 연결) 정보 보기

```sh
x nets view internet
```

'route' 테이블 정보를 TSV 형식으로 출력

```sh
x nets view --tsv route
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x nets view](/ko/mod/nets/view.md) | 지정된 테이블의 자세한 정보를 표시하며, 대화형 선택 또는 테이블 이름 직접 지정을 지원합니다 |
| [x nets update](/ko/mod/nets/update.md) | 모든 테이블의 데이터를 업데이트 |
| [x nets ls](/ko/mod/nets/ls.md) | 사용 가능한 모든 테이블 나열 |

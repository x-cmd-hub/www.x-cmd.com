---
url: /ko/mod/host.md
---
# x host

/etc/hosts 파일을 통해 로컬 호스트 이름과 IP 주소 매핑을 관리합니다.

자동 백업 및 sudo 권한 처리 기능을 갖춘 안전한 편집을 제공합니다.


::: tip 'x host' 또는 'x host app'을 사용하여 페이지 매김 대화형 표시를 수행합니다
'x host cat'를 사용하여 파이프 스크립트에서 전체 출력을 얻습니다

편집에는 /etc/hosts에 대한 sudo 권한이 필요합니다
:::


## 예시

예: TTY 인식 페이지 매김으로 호스트 표시

```sh
x host
```

예: 모든 호스트 이름 매핑 보기 (파이프 친화적)

```sh
x host cat
```

예: localhost의 IP 주소 가져오기

```sh
x host get localhost
```

예: 로컬 개발 도메인 매핑 추가

```sh
x host ed myapp.local=192.168.1.100
```

예: 호스트 이름 매핑 제거

```sh
x host ed -myapp.local
```

예: 호스트를 위한 대화형 퍼지 검색

```sh
x host fz
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x host cat](/ko/mod/host/cat.md) | hosts 파일 내용 표시 |
| [x host get](/ko/mod/host/get.md) | 호스트 이름의 IP 주소 가져오기 |
| [x host ed](/ko/mod/host/ed.md) | hosts 파일 항목 편집 |
| [x host fz](/ko/mod/host/fz.md) | 호스트를 위한 대화형 퍼지 검색 |
| [x host app](/ko/mod/host/app.md) | TTY 인식 페이지 매김으로 호스트 표시 |

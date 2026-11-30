---
url: /ko/mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/)는 로밍, 간헐적 연결, 스마트한 로컬 에코, 줄 편집을 지원하는 대화형 SSH 대안입니다.

이 모듈은 로컬 mosh 명령을 우선 사용합니다. 사용할 수 없는 경우 pixi를 통해 다운로드하여 실행하므로 설치가 필요 없고 환경이나 시스템 의존성에 영향을 주지 않습니다(Windows는 아직 지원되지 않습니다).

pixi에 대한 자세한 내용은 https://prefix.dev/ 를 방문하거나 `pixi --help`를 실행하세요.

## 예시

원격 서버에 연결하기

```sh
x mosh root@192.168.1.134
```

Mosh UDP 80 포트 선택하기

```sh
x mosh -p 80 root@192.168.1.134
```

2222 포트를 사용하여 원격 서버에 연결하기

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

'mosh -h' 명령과 동일

```sh
x mosh -- -h
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mosh --](/ko/mod/mosh/--.md) | 'mosh' 명령을 직접 실행하기 |

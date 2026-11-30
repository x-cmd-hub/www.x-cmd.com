---
url: /ko/mod/gcal.md
---
# x gcal

이 확장 모듈은 GNU gcal을 감싸 설정과 동작 사용자화를 단순화하고 기능을 한층 확장합니다.

## 예시

대화형 구성을 시작해 국가 코드와 달력 형식을 설정한다

```sh
x gcal --init
```

이번 달 달력을 출력한다.

```sh
x gcal
```

2025년 달력을 출력한다.

```sh
x gcal 2025
```

휴일용으로 지원되는 모든 국가 코드를 나열한다

```sh
x gcal cc
```

중국 공식 휴일을 사용하도록 달력을 설정한다

```sh
x gcal --cfg cc=CN
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gcal -hh](/ko/mod/gcal/-hh.md) | 확장된 도움말을 표시하고 프로그램을 종료한다 |
| [x gcal -L](/ko/mod/gcal/-L.md) | 소프트웨어 라이선스를 표시하고 프로그램을 종료한다 |
| [x gcal -V](/ko/mod/gcal/-V.md) | 버전 정보를 표시하고 프로그램을 종료한다 |
| [x gcal -p](/ko/mod/gcal/-p.md) | 외부 페이저 `less`를 통해 출력을 전달한다 |
| [x gcal init](/ko/mod/gcal/init.md) | 대화형 모드로 설정을 초기화한다 |
| [x gcal cfg](/ko/mod/gcal/cfg.md) | 구성 파일과 환경 설정(국가 코드, 달력 유형 등)을 관리한다 |
| [x gcal cur](/ko/mod/gcal/cur.md) | 현재 세션 기본값 관리 |
| [x gcal cc](/ko/mod/gcal/cc.md) | 휴일 설정에 지원되는 국가 코드를 표시한다 |
| [x gcal --runmain](/ko/mod/gcal/--runmain.md) | gcal 명령을 직접 실행한다(시스템에 설치된 gcal을 우선 사용하고, 없으면 pixi exec가 제공하는 gcal을 사용한다). |

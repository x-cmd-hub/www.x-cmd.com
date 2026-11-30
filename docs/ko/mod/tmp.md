---
url: /ko/mod/tmp.md
---
# x tmp

크로스 플랫폼 임시 파일 및 디렉터리 관리 도구.

임시 경로 가져오기, 임시 파일/디렉터리 생성, 임시 루트 설정을 지원합니다.

시스템 임시 디렉터리($TMPDIR)를 자동으로 인식하여 크로스 플랫폼 호환성을 보장합니다.


::: tip 기본적으로 시스템 환경 변수 $TMPDIR를 임시 디렉터리로 사용합니다.
`x tmp root set <path>`로 사용자 지정 임시 루트를 설정할 수 있습니다.

`x tmp root` 또는 `x tmp root get`으로 현재 설정을 확인할 수 있습니다.



**개발자 참고**: 접미사 `_`가 붙은 하위 명령(path_, mkdir_, mkfile_, root_)은 내부 고성능 버전으로,

결과를 stdout이 아닌 `x_` 변수에 저장하므로 스크립트에서 재사용하기 좋습니다.

오버헤드를 줄이기 위해 help 및 자동 완성을 지원하지 않습니다.
:::


## 예시

예: 시스템 임시 디렉터리 경로 가져오기

```sh
x tmp path
```

예: 하위 경로의 전체 임시 경로 가져오기

```sh
x tmp path myapp/logs
```

예: 현재 임시 루트 보기 (기본값 get)

```sh
x tmp root
```

예: 현재 임시 루트 디렉터리 가져오기

```sh
x tmp root get
```

예: 사용자 지정 임시 루트 디렉터리 설정

```sh
x tmp root set /var/tmp
```

예: 임시 디렉터리 안에 하위 디렉터리 생성

```sh
x tmp mkdir mydir
```

예: 무작위 접미사가 붙은 임시 디렉터리 생성

```sh
x tmp mkdir --prefix myapp
```

예: 임시 디렉터리에 빈 파일 생성

```sh
x tmp mkfile myfile.txt
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tmp path](/ko/mod/tmp/path.md) | 임시 디렉터리 경로 가져오기, 하위 경로 지정 가능 |
| [x tmp mkfile](/ko/mod/tmp/mkfile.md) | 임시 디렉터리에 빈 파일 생성 |
| [x tmp mkdir](/ko/mod/tmp/mkdir.md) | 임시 하위 디렉터리 생성, --prefix로 무작위 접미사 지정 가능 |
| [x tmp root](/ko/mod/tmp/root.md) | 임시 루트 디렉터리 관리 (기본값 get) |

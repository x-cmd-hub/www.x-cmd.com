---
url: /ko/mod/ccmd.md
---
# x ccmd

명령 실행 결과를 캐시하여 시간이 오래 걸리는 명령을 다시 실행하지 않도록 합니다.

캐시 만료 시간(n[smhdw] 형식), 자동 무효화 및 갱신을 지원합니다.

curl이나 복잡한 쿼리처럼 느린 작업의 캐시에 적합합니다.


::: tip **기본 실행 방식**: `x ccmd -- <command>` 은 명령 출력을 바로 캐시합니다
**시간 단위**: s(초), m(분), h(시), d(일), w(주) - 기본값 1d

**사용 예시**: `x ccmd 1h -- curl https://api.example.com/data`



**주의**: exec 서브명령을 사용할 때 ccmd 인자와 실행할 명령을 구분하기 위해 -- 가

필수입니다
:::


## 예시

예시: ls 명령 결과 캐시(기본값 1일)

```sh
x ccmd -- ls -la
```

예시: HTTP 요청을 1시간 캐시

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

예시: IP 지리 조회 쿼리를 30분 캐시

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

예시: curl 명령의 캐시 경로 보기

```sh
x ccmd which curl
```

예시: curl 명령의 캐시 삭제

```sh
x ccmd invalidate curl
```

예시: 모든 캐시 삭제

```sh
x ccmd clear
```

예시: 사용자 정의 캐시 디렉터리 사용

```sh
x ccmd setup /tmp/my-cache
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ccmd which](/ko/mod/ccmd/which.md) | 지정된 명령의 캐시 파일 경로 보기 |
| [x ccmd clear](/ko/mod/ccmd/clear.md) | 모든 캐시 파일 삭제 |
| [x ccmd invalidate](/ko/mod/ccmd/invalidate.md) | 지정된 명령의 캐시를 무효화하며, 다음 실행 시 다시 생성됩니다 |
| [x ccmd setup](/ko/mod/ccmd/setup.md) | 사용자 정의 캐시 디렉터리 설정(기본값은 시스템 임시 디렉터리) |
| [x ccmd teardown](/ko/mod/ccmd/teardown.md) | 사용자 정의 캐시 디렉터리 설정을 정리하고 제거 |
| [x ccmd exec](/ko/mod/ccmd/exec.md) | 명령을 실행하고 결과 캐시(기본 서브명령) |
| [x ccmd v1](/ko/mod/ccmd/v1.md) | v1 API 인터페이스(내부 사용) |
| [x ccmd _x_cmd_advise_json](/ko/mod/ccmd/_x_cmd_advise_json.md) | advise JSON 생성(내부 사용) |

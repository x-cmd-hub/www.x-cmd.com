---
url: /ko/mod/scoop.md
---
# x scoop

scoop을 기반으로 한 강화 모듈로, 자동 다운로드, 효율적인 검색, 미러 가속, 명령어 완성을 제공하여 셸과 원활하게 통합됩니다

## 예시

설치된 소프트웨어 나열

```sh
x scoop ls/list
```

aria2를 활성화해 여러 스레드로 패키지 다운로드

```sh
x scoop aria2 enable
```

Telegram에 대한 자세한 정보 보기

```sh
x scoop info telegram --verbose
```

로컬 캐시를 사용하지 않고 원격 소스에서 최신 Telegram을 다시 다운로드

```sh
x scoop install telegram --no-cache
```

현재 사용 가능한 buckets 보기

```sh
x scoop bucket list
```

알려진 bucket 추가

```sh
x scoop bucket add <bucket>
```

서드파티 bucket 추가

```sh
x scoop bucket add <name> <repo>
```

서드파티 bucket에서 다운로드

```sh
x scoop install <bucket name>/<app_name>
```

네이티브 프록시 명령 사용

```sh
x scoop config proxy 127.0.0.0:8888
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x scoop qs](/ko/mod/scoop/qs.md) | scoop-search를 사용해 사용할 수 있는 애플리케이션을 빠르게 찾습니다 |
| [x scoop aria2](/ko/mod/scoop/aria2.md) | aria2 활성화/비활성화 |
| [x scoop config](/ko/mod/scoop/config.md) | 설정 값 조회 또는 변경 |
| [x scoop proxy](/ko/mod/scoop/proxy.md) | x-cmd proxy 모듈로 프록시 사용 |
| [x scoop mirror](/ko/mod/scoop/mirror.md) | Scoop이 현재 사용하는 미러를 표시하거나 변경 |
| [x scoop ls](/ko/mod/scoop/ls.md) | 설치된 애플리케이션 나열 |
| [x scoop la](/ko/mod/scoop/la.md) | 설치할 수 있는 모든 소프트웨어 나열 |
| [x scoop ddgo](/ko/mod/scoop/ddgo.md) | DuckDuckGo를 사용해 github.com/ScoopInstaller에서 관련 정보를 검색 |
| [x scoop ddgoai](/ko/mod/scoop/ddgoai.md) | DuckDuckGo와 AI 모듈을 사용해 github.com/ScoopInstaller의 관련 정보를 요약하고 걸러냅니다 |
| [x scoop --](/ko/mod/scoop/--.md) | scoop 네이티브 명령 실행 |

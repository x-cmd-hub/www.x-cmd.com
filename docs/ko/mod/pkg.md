---
url: /ko/mod/pkg.md
---
# x pkg

x를 통해 설치된 모든 패키지(소프트웨어, 플러그인, 언어)를 관리합니다. 검색, 설치, 링크, 환경 변수 부트스트래핑 및 가비지 컬렉션을 지원합니다.

## 예시

node의 기본 버전을 설치하고 배포합니다

```sh
x pkg add node
```

다운로드 가능한 모든 java 버전을 나열합니다

```sh
x pkg ls -a node
```

node v20.11.1의 shim 실행 파일을 pkg 공용 bin 디렉터리에 심볼릭 링크하여 node를 전역에서 활성화합니다

```sh
x pkg link node v20.11.1
```

지정된 pkg 패키지를 삭제합니다

```sh
x pkg gc node
```

pkg 소프트웨어 패키지 정보를 업데이트합니다

```sh
x pkg update
```

node 기본 버전의 sociality 값을 가져옵니다

```sh
x pkg sociality get node
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pkg try](/ko/mod/pkg/try.md) | 지정된 패키지를 현재 셸 세션 환경에서 시도하도록 설정합니다 |
| [x pkg untry](/ko/mod/pkg/untry.md) | 셸 세션 환경에서 시도 중인 패키지를 취소합니다 |
| [x pkg use](/ko/mod/pkg/use.md) | 지정된 패키지를 전역 환경에 설정합니다 |
| [x pkg unuse](/ko/mod/pkg/unuse.md) | 지정된 패키지가 use link로 연결된 환경을 제거합니다 |
| [x pkg upgrade](/ko/mod/pkg/upgrade.md) | 전역 환경에서 사용 중인 지정 패키지의 버전을 업그레이드합니다(기본값은 'default' 버전) |
| [x pkg add](/ko/mod/pkg/add.md) | 지정된 패키지를 설치하고 배포합니다 |
| [x pkg sociality](/ko/mod/pkg/sociality.md) | 지정된 pkg 패키지의 환경 구성 모드(sociality)를 설정합니다 |
| [x pkg link](/ko/mod/pkg/link.md) | shim 실행 파일을 이미 전역 PATH에 포함된 pkg 공용 bin 디렉터리에 심볼릭 링크하여 pkg 패키지를 전역에서 사용하도록 설정합니다 |
| [x pkg path](/ko/mod/pkg/path.md) | 지정된 패키지의 bin 디렉터리를 현재 환경의 PATH에 추가하여 pkg 패키지를 활성화합니다(현재 셸 세션에서만 유효) |
| [x pkg boot](/ko/mod/pkg/boot.md) | 패키지에 필요한 환경 변수를 설정합니다. 예를 들어 java의 JAVA_HOME |
| [x pkg unboot](/ko/mod/pkg/unboot.md) | pkg 모듈이 패키지에 설정한 환경 변수를 지웁니다 |
| [x pkg gc](/ko/mod/pkg/gc.md) | pkg 패키지를 가능한 한 재활용합니다 |
| [x pkg update](/ko/mod/pkg/update.md) | 모든 pkg 패키지의 메타데이터 구성 파일을 업데이트합니다 |
| [x pkg info](/ko/mod/pkg/info.md) | pkg 패키지 정보를 표시합니다 |
| [x pkg which](/ko/mod/pkg/which.md) | bin 파일 경로를 표시합니다 |
| [x pkg default_version](/ko/mod/pkg/default_version.md) | 애플리케이션의 기본 버전을 검색합니다 |
| [x pkg ls](/ko/mod/pkg/ls.md) | 다운로드된 모든 소프트웨어를 나열합니다 |
| [x pkg ll](/ko/mod/pkg/ll.md) | 메타데이터에서 사용 가능한 모든 패키지를 나열합니다 |
| [x pkg xbin](/ko/mod/pkg/xbin.md) | 패키지를 위한 래퍼 함수를 생성하고 해당 bin 경로를 표시합니다 |

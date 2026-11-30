---
url: /ko/mod/service.md
---
# x service

시스템 서비스 관리(시작, 중지, 재시작, 상태 확인)를 제공합니다.

서비스 로그 보기, 활성 상태 확인, 일시 중지/재개를 지원합니다.


::: tip 서비스 이름에는 .service 접미사가 있어도 되고 없어도 됩니다.
log 서브명령을 사용해 서비스의 실시간 로그 출력을 확인할 수 있습니다.
:::


## 예시

예시: nginx 서비스 시작

```sh
x service start nginx
```

예시: nginx 서비스 중지

```sh
x service stop nginx
```

예시: nginx 서비스 재시작

```sh
x service restart nginx
```

예시: nginx 서비스 상태 확인

```sh
x service status nginx
```

예시: nginx 서비스 로그 보기

```sh
x service log nginx
```

예시: nginx 서비스가 활성 상태인지 확인

```sh
x service isalive nginx
```

예시: nginx 서비스 일시 중지

```sh
x service pause nginx
```

예시: nginx 서비스 재개

```sh
x service resume nginx
```

예시: myservice를 부팅 자동 시작에 등록

```sh
x service install myservice
```

예시: myservice를 부팅 자동 시작에서 제거

```sh
x service uninstall myservice
```

## 사용법

```sh
x service [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 서비스 이름 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x service start](/ko/mod/service/start.md) | 지정된 서비스를 시작합니다 |
| [x service stop](/ko/mod/service/stop.md) | 지정된 서비스를 중지합니다 |
| [x service restart](/ko/mod/service/restart.md) | 지정된 서비스를 재시작합니다 |
| [x service status](/ko/mod/service/status.md) | 서비스 상태 보기 |
| [x service log](/ko/mod/service/log.md) | 서비스 로그 보기 |
| [x service isalive](/ko/mod/service/isalive.md) | 서비스가 활성 상태인지 확인 |
| [x service pause](/ko/mod/service/pause.md) | 서비스 일시 중지 |
| [x service resume](/ko/mod/service/resume.md) | 일시 중지된 서비스를 재개합니다 |
| [x service rm](/ko/mod/service/rm.md) | 서비스 제거 |
| [x service install](/ko/mod/service/install.md) | 서비스를 부팅 자동 시작에 등록 (launchd plist 또는 systemd unit 생성) |
| [x service uninstall](/ko/mod/service/uninstall.md) | 서비스를 부팅 자동 시작에서 제거 |

---
url: /ko/mod/bwh.md
---
# x bwh

명령줄에서 BandwagonHost VPS 서버를 관리합니다.
## 소개



bwh 모듈은 x-cmd 팀이 BandwagonHost API 를 기반으로 Shell 과 AWK 로 감싼 BandwagonHost CLI 모듈입니다. BandwagonHost 플랫폼의 VPS 서버를 가볍고 효율적으로 관리하는 것이 목표입니다.



## 주요 기능


- x-cmd 의 모듈 중 하나로, bwh 모듈은 별도 설치 없이 바로 쓸 수 있는 완전한 기능과 친절한 명령줄 완성을 제공합니다.
- bwh 모듈은 명령 설계에서 x-cmd CLI 의 설계 철학이 따라 다른 x-cmd CLI 와도 일관성을 유지합니다.
- x-cmd TUI 시스템을 활용해 일관되고 사용자 친화적인 명령줄 인터페이스를 제공합니다.
- 반환된 정보를 걸러내 통합해 더 읽기 쉬운 형태로 바꾸어 사용자 경험을 높입니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh current](/ko/mod/bwh/current.md) | 현재 VPS 구성을 확인하거나 변경합니다. |
| [x bwh --cfg](/ko/mod/bwh/--cfg.md) | 설정 파일을 관리합니다. |
| [x bwh sshkey](/ko/mod/bwh/sshkey.md) | VPS의 SSH 키를 관리합니다. |
| [x bwh iso](/ko/mod/bwh/iso.md) | VPS의 ISO 이미지를 관리합니다. |
| [x bwh privateip](/ko/mod/bwh/privateip.md) | VPS의 사설 IP 주소를 관리합니다. |
| [x bwh info](/ko/mod/bwh/info.md) | VPS에 대한 자세한 정보를 표시합니다. |
| [x bwh start](/ko/mod/bwh/start.md) | VPS를 시작합니다. |
| [x bwh stop](/ko/mod/bwh/stop.md) | VPS를 중지합니다. |
| [x bwh restart](/ko/mod/bwh/restart.md) | VPS를 재시작합니다. |
| [x bwh kill](/ko/mod/bwh/kill.md) | 응답하지 않는 VPS를 강제로 중지합니다.  주의해서 사용하세요! |
| [x bwh unsuspend](/ko/mod/bwh/unsuspend.md) | 정책 위반으로 일시 중지된 VPS의 중지 상태를 해제합니다. `record_id`가 필요합니다. |
| [x bwh clonefromexternalserver](/ko/mod/bwh/clonefromexternalserver.md) | 외부 소스에서 서버를 복제합니다. |
| [x bwh sethostname](/ko/mod/bwh/sethostname.md) | VPS의 새 호스트 이름을 설정합니다. |
| [x bwh setptr](/ko/mod/bwh/setptr.md) | VPS의 IP 주소에 새 PTR(역방향 DNS) 레코드를 설정합니다. |
| [x bwh resetrootpassword](/ko/mod/bwh/resetrootpassword.md) | VPS의 새로운 root 비밀번호를 생성하고 설정합니다. |
| [x bwh reinstall](/ko/mod/bwh/reinstall.md) | VPS의 운영체제를 다시 설치합니다. |
| [x bwh sh](/ko/mod/bwh/sh.md) | VPS에서 셸 명령이나 스크립트를 실행합니다. |
| [x bwh snapshot](/ko/mod/bwh/snapshot.md) | VPS의 스냅샷을 관리합니다. |
| [x bwh backup](/ko/mod/bwh/backup.md) | VPS의 백업을 관리합니다. |
| [x bwh migrate](/ko/mod/bwh/migrate.md) | VPS를 다른 위치로 이전합니다. |
| [x bwh policyviolation](/ko/mod/bwh/policyviolation.md) | 정책 위반을 관리합니다. |

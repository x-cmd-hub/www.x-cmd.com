---
url: /ko/mod/root.md
---
# x root

x-cmd 루트 디렉터리 관리

## 예시

x-cmd 루트 디렉터리가 가리키는 실제 경로를 표시한다

```sh
x root repoint
```

루트 인스턴스 폴더를 ~/disk2/x-cmd-root 로 옮긴다. 원래의 ___X_CMD_ROOT 경로는 그것을 가리키는 심볼릭 링크로 남는다

```sh
x root repoint apply ~/disk2/x-cmd-root
```

repoint를 되돌려 루트 인스턴스 폴더를 기본 경로로 되돌린다

```sh
x root repoint revoke
```

x-cmd의 모든 주요 변수와 해당 디렉터리 경로 나열

```sh
x root
```

dotconfig 링크를 활성화하고 설정을 ~/.config/x-cmd-cfg 로 옮긴다

```sh
x root dotconfig activate
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x root ls](/ko/mod/root/ls.md) | x-cmd의 모든 주요 변수와 해당 디렉터리 경로 나열 |
| [x root repoint](/ko/mod/root/repoint.md) | x-cmd 루트 디렉터리(`___X_CMD_ROOT`)가 실제로 가리키는 곳을 관리한다 — 루트 인스턴스 폴더를 다른 위치로 옮기고 원래 위치에는 심볼릭 링크를 남긴다 |
| [x root dotconfig](/ko/mod/root/dotconfig.md) | chezmoi 같은 도구로 쉽게 전역 동기화할 수 있도록 x-cmd 모듈 설정을 ~/.config 로 매핑한다 |

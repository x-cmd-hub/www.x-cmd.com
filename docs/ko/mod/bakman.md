---
url: /ko/mod/bakman.md
---
# x bakman

간단한 파일 백업 및 복원 도구.



기능:
- 타임스탬프가 포함된 백업을 자동 생성
- 백업 나열, 복원 및 정리 지원
- 백업은 원래 경로 구조 그대로 저장됩니다


::: tip 백업 저장 위치: $___X_CMD_ROOT_DATA/bakman/
타임스탬프 형식: YYMMDD_HHMMSS
:::


## 예시

예: 단일 파일 백업

```sh
x bakman backup /path/to/config.json
```

예: 여러 설정 파일 일괄 백업

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

예: 모든 백업 나열

```sh
x bakman list
```

예: 파일의 모든 백업 버전 나열

```sh
x bakman list /path/to/config.json
```

예: 최신 버전으로 복원

```sh
x bakman restore /path/to/config.json
```

예: 지정 버전으로 복원

```sh
x bakman restore /path/to/config.json 260319_075050
```

예: 최신 백업의 전체 경로 표시

```sh
x bakman latest /path/to/config.json
```

예: 오래된 백업 정리, 최신 5개 유지(기본값)

```sh
x bakman clean /path/to/config.json
```

예: 개수 사용자 지정, 최신 10개 유지

```sh
x bakman clean /path/to/config.json 10
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bakman backup](/ko/mod/bakman/backup.md) | 파일의 타임스탬프 백업 생성 |
| [x bakman restore](/ko/mod/bakman/restore.md) | 백업에서 파일 복원 |
| [x bakman list](/ko/mod/bakman/list.md) | 백업 파일 목록 보기 |
| [x bakman clean](/ko/mod/bakman/clean.md) | 오래된 백업을 정리하고 최신 N개 유지 |
| [x bakman latest](/ko/mod/bakman/latest.md) | 파일의 최신 백업 경로 표시 |

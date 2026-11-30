---
url: /ko/mod/bakman/restore.md
---
# x bakman restore

백업에서 파일 복원

## 예시

예: 최신 버전 복원

```sh
x bakman restore /path/to/config.json
```

예: 지정 버전 복원

```sh
x bakman restore /path/to/config.json 260319_075050
```

## 사용법

```sh
x bakman restore <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 복원할 파일 경로 |
| `#2` | 백업 버전 타임스탬프(선택 사항, 기본값은 최신) |

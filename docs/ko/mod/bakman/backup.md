---
url: /ko/mod/bakman/backup.md
---
# x bakman backup

파일의 타임스탬프 백업 생성

## 예시

예: 단일 파일 백업

```sh
x bakman backup /path/to/config.json
```

예: 여러 설정 파일 일괄 백업

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## 사용법

```sh
x bakman backup <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 백업할 파일 경로(여러 개 가능) |

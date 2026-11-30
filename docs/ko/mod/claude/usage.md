---
url: /ko/mod/claude/usage.md
---
# x claude usage

토큰 사용량과 비용 분석

## 예시

최근 7일간의 토큰 사용량과 비용 표시

```sh
x claude usage
```

2025-12-25부터 현재까지의 토큰 사용량과 비용을 표시합니다

```sh
x claude usage daily --start 2025-12-25
```

프로젝트별로 그룹화된 토큰 사용량과 비용 표시

```sh
x claude usage projects
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | 일일 토큰 사용량 및 비용 |
| [x claude usage monthly](#x-claude-usage-monthly) | 월간 토큰 사용량과 비용 |
| [x claude usage projects](#x-claude-usage-projects) | 프로젝트별 토큰 사용량 및 비용 |


### x claude usage daily

일일 토큰 사용량 및 비용


- **사용법**:

```sh
x claude usage daily [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--start` |  | 시작일 |
| `--end` |  | 종료일 |


### x claude usage monthly

월간 토큰 사용량과 비용


- **사용법**:

```sh
x claude usage monthly [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--start` |  | 시작 월 |
| `--end` |  | 종료 월 |


### x claude usage projects

프로젝트별 토큰 사용량 및 비용


- **사용법**:

```sh
x claude usage projects
```
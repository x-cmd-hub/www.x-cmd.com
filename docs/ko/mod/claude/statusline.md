---
url: /ko/mod/claude/statusline.md
---
# x claude statusline

Claude Code의 상태 줄 구성 요소를 관리합니다 (`x theme statusline`과 동일)

## 예시

el 테마로 Claude Code 상태 표시줄 설정 (기본값)

```sh
x claude stl setup
```

"ice" 테마를 사용하여 Claude Code 상태 표시줄 설정

```sh
x claude stl setup --theme ice
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claude statusline setup](#x-claude-statusline-setup) | 지정된 theme으로 Claude Code 상태 표시줄을 설정합니다 |


### x claude statusline setup

지정된 theme으로 Claude Code 상태 표시줄을 설정합니다


- **사용법**:

```sh
x claude statusline|stl setup [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--theme` |  | 상태 줄 테마 지정 |

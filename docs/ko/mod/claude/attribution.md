---
url: /ko/mod/claude/attribution.md
---
# x claude attribution

AI 생성 콘텐츠 저작자 표시 설정 관리

## 예시

기본 AI 저작자 표시 메시지 설정

```sh
x claude attr use
```

기본 저작자 표시를 지정한 Co-Authored-By 메시지로 설정합니다

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

AI 저자 표시 메시지를 전역으로 설정

```sh
x claude attr use -g
```

현재 저작자 표시 설정 표시

```sh
x claude attr cat
```

전역 저자 귀속 설정 표시

```sh
x claude attr cat -g
```

저작자 표시 설정 제거

```sh
x claude attr rm
```

전역 저작자 표시 설정 제거

```sh
x claude attr rm -g
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | 커밋 저자 표시 메시지 설정 |
| [x claude attribution rm](#x-claude-attribution-rm) | 커밋 저자 표시 설정 제거 |
| [x claude attribution cat](#x-claude-attribution-cat) | 현재 저자 귀속 설정 파일 표시 |


### x claude attribution use

커밋 저자 표시 메시지 설정


- **사용법**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Co-Author 이름 지정 |
| `--msg` |  |  |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-g`, `--global` | 전역 사용자 환경에서 저작자 표시를 설정합니다 |


### x claude attribution rm

커밋 저자 표시 설정 제거


- **사용법**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-g`, `--global` | 전역 사용자 환경에서 저작자 표시 제거 |


### x claude attribution cat

현재 저자 귀속 설정 파일 표시


- **사용법**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-g`, `--global` | 전역 사용자 환경의 저작자 표시 보기 |

---
url: /ko/mod/ps/tree.md
---
# x ps tree

BFS 순회를 사용하여 프로세스 트리를 표시합니다.

여러 출력 형식을 지원하며 stdout을 기준으로 자동 감지할 수 있습니다.

## 예시

예시: PID 1의 프로세스 트리 표시(기본 TSV 출력)

```sh
x ps tree 1
```

예시: CSV 형식으로 출력

```sh
x ps tree 1 --csv
```

예시: 자식 프로세스 PID만 출력

```sh
x ps tree 1 --pidlist
```

예시: 역순 출력(리프에서 루트 방향)

```sh
x ps tree 1 --reverse
```

예시: 대화형 UI로 보기

```sh
x ps tree 1 --app
```

## 사용법

```sh
x ps tree <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 트리 순회의 루트 PID(기본값: 1) |

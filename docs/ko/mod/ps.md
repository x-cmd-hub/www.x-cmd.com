---
url: /ko/mod/ps.md
---
# x ps

실행 중인 프로세스 정보를 표시하는 PS 프로세스 상태 뷰어.

대화형 보기, 여러 출력 형식(CSV, JSON, TSV) 등을 지원합니다.

## 예시

예시: 대화형 csv 앱으로 프로세스 보기

```sh
x ps
```

예시: fzf를 사용하여 프로세스를 대화형으로 보기

```sh
x ps fz
```

예시: 현재 프로세스의 시작 시간 가져오기

```sh
x ps stime
```

예시: PID 1234의 시작 시간 가져오기

```sh
x ps stime 1234
```

예시: CSV 형식으로 출력

```sh
x ps --csv
```

예시: ps 데이터를 JSON 형식으로 변환

```sh
ps -ef | x ps --tojson
```

예시: 프로세스 정보를 JSON 형식으로 출력

```sh
x ps --json
```

예시: ps aux 출력을 CSV로 변환

```sh
ps aux | x ps --tocsv
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ps fz](/ko/mod/ps/fz.md) | fzf를 사용하여 프로세스를 대화형으로 보기 |
| [x ps stime](/ko/mod/ps/stime.md) | 프로세스 시작 시간을 타임스탬프로 가져오기 |
| [x ps tree](/ko/mod/ps/tree.md) | BFS 순회를 사용하여 프로세스 트리를 표시합니다.

여러 출력 형식을 지원하며 stdout을 기준으로 자동 감지할 수 있습니다. |
| [x ps monitor](/ko/mod/ps/monitor.md) | 단일 PID의 CPU/메모리 사용량을 1초마다 폴링하고 마지막에 cpu, rss_kb, threads 및 (Linux의 경우) children의 min/max/avg를 포함한 YAML 요약을 출력합니다. 기본 샘플 수는 5이며, -c 0을 사용하면 Ctrl-C 또는 프로세스 종료까지 계속 실행됩니다. |
| [x ps --tocsv](/ko/mod/ps/--tocsv.md) | ps 데이터를 CSV 형식으로 변환 |
| [x ps --tojson](/ko/mod/ps/--tojson.md) | ps 데이터를 JSON 형식으로 변환 |

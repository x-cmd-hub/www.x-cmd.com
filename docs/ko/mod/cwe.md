---
url: /ko/mod/cwe.md
---
# x cwe

x-cmd가 구동하는 CWE 명령줄 인터페이스는 curl을 통해 MITRE CWE 카탈로그를 가져옵니다.


::: tip
- API 키가 필요 없습니다. 데이터는 공개 MITRE CWE 카탈로그에서 직접 가져옵니다.
- 첫 호출은 `2000.csv.zip`(~640 KB)을 다운로드하여 로컬에 캐시합니다.
- 캐시된 카탈로그는 거의 바뀌지 않습니다(30일 TTL). `x cwe update`로 강제로 새로 고치세요.
- 카탈로그는 매우 큽니다(969개 이상) — 대화형 탐색은 `x cwe fz`, 스크립트 처리는 `x cwe ls --tsv | grep <pattern>`를 사용하세요.
- 전체 레코드(설명, 관련 약점, 완화 조치, 결과, 관찰된 예시)는 `x cwe info CWE-NNN`을 사용하세요.
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cwe info](/ko/mod/cwe/info.md) | id로 하나 이상의 CWE 레코드 조회 (전체 설명, 관련 약점, 완화 조치, 결과 등) |
| [x cwe ls](/ko/mod/cwe/ls.md) | 캐시된 모든 CWE 행을 스트리밍합니다. TTY → fzf 선택기, 파이프 → TSV. 캐시가 오래된 경우(30일 초과) 자동으로 새로 고칩니다. |
| [x cwe fz](/ko/mod/cwe/fz.md) | 캐시된 모든 CWE에 대한 대화형 fzf 선택기 |
| [x cwe update](/ko/mod/cwe/update.md) | MITRE에서 로컬 CWE 캐시 새로 고치기 |
| [x cwe data](/ko/mod/cwe/data.md) | 로컬 CWE 캐시 관리 및 위치, 상태, 기본 URL 조회 |
| [x cwe --](/ko/mod/cwe/--.md) | `x cwe info` 단축형 — 단독 인자를 CWE id로 취급 |

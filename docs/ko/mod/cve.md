---
url: /ko/mod/cve.md
---
# x cve

x-cmd 기반 CVE 명령줄 인터페이스가 curl을 통해 x-cmd/cve 에서 CVE 인덱스를 가져옵니다.


::: tip x cve                          # 캐시된 모든 CVE 탐색 / fzf (최신순)
- **실제로 쓰게 될 4가지 명령:**
  ```sh
  x cve info CVE-2024-0001       # id로 조회 (또는 `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # 전체 원본 레코드 가져오기 (영향, CWE, 참조, ADP)
  x shodan cve CVE-2024-0001     # Shodan으로 보강: EPSS, KEV, 익스플로잇, 벤더 권고
  ```

  &lt;https://x-cmd.com/mod/cve&gt; 및 &lt;https://x-cmd.com/mod/shodan/cve&gt; 참고.
- API 키도 sudo도 백그라운드 서비스도 필요 없습니다. `x cve`는 가벼운 셸 모듈로, 연도별 xz 압축 TSV를 `github.com/x-cmd/cve/releases/download/data/`에 매일 게시합니다.
- **" exploitable한지, 누가 영향을 받는지, 패치가 무엇인지" 알아야 할 때에는 `x shodan cve`로 한 번 더 가는 것이 가치가 있습니다** — Shodan은 원본 CVE 레코드에는 없는 EPSS, KEV 목록, 익스플로잇 분석, 벤더 권고를 모아줍니다.
- 두 번째 호출부터는 캐시 적중: 당년은 1일마다 갱신되고, 예전 연도는 180일 동안 캐시에 유지됩니다.
- 단축형: `x cve 2026`은 `x cve year --tsv 2026`과 같고, `x cve 2026-9999`는 `x cve info CVE-2026-9999`와 같으며, `x cve 2026-05`는 `x cve year 2026 | grep CVE-2026-05`와 같습니다.
- 전체 원본 레코드(영향 제품, CWE, 참조, 타임라인, ADP)는 `x cve detail CVE-YYYY-NNNN`을 사용하세요.
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cve info](/ko/mod/cve/info.md) | id로 CVE 레코드 한 개 이상 조회(연도별 경량 캐시, 빠른 필드만) |
| [x cve detail](/ko/mod/cve/detail.md) | CVEProject/cvelistV5 에서 전체 원본 레코드 가져오기(영향 제품, CWE, 참조, 지표, 타임라인, ADP) |
| [x cve year](/ko/mod/cve/year.md) | 특정 연도에 게시된 CVE 둘러보기 |
| [x cve recent](/ko/mod/cve/recent.md) | 가장 최근에 게시된 CVE 보여주기 |
| [x cve ls](/ko/mod/cve/ls.md) | 캐시된 모든 CVE 행을 스트리밍합니다. TTY면 fzf 선택기, 파이프면 TSV로 출력됩니다. 今年·작년 파일이 오래되면(&gt;1시간) 자동으로 갱신합니다. |
| [x cve fz](/ko/mod/cve/fz.md) | 캐시된 모든 CVE에 대한 대화형 fzf 선택기 |
| [x cve update](/ko/mod/cve/update.md) | 로컬 CVE 캐시 새로 고침(매니페스트 + 모든 연도 파일) |
| [x cve data](/ko/mod/cve/data.md) | 로컬 CVE 캐시 관리 및 위치, 상태, 기본 URL 조회 |
| [x cve repo](/ko/mod/cve/repo.md) | CVEProject/cvelistV5 전체 로컬 복제본 관리(레거시) |
| [x cve --](/ko/mod/cve/--.md) | `x cve info` 단축형 — 옵션 없는 인자를 CVE id로 취급 |

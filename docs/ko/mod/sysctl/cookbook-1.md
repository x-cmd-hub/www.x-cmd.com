---
url: /ko/mod/sysctl/cookbook-1.md
---

# x sysctl | 강화된 커널 파라미터 뷰어

`sysctl` 은 커널 파라미터를 보고 수정하는 명령어지만, 네이티브 명령어의 출력은 장황해서 읽기 어렵습니다. **x sysctl** 은 더 직관적인 인터랙티브 인터페이스를 제공해, 커널 파라미터 확인을 단순하고 효율적으로 만들어 줍니다.

## 빠른 시작

### 인터랙티브 탐색 (기본)

```bash
x sysctl
```

터미널에서 인터랙티브 TUI 인터페이스를 실행합니다:
- 방향키로 이동
- 파라미터 이름과 현재 값을 실시간으로 표시
- `q` 를 눌러 종료

### 특정 파라미터 검색하기

```bash
x sysctl fz
```

fzf 인터랙티브 검색을 실행합니다:
- 키워드를 입력해 실시간으로 걸러냅니다 (예: VM 관련 파라미터는 `vm`)
- 퍼지 매칭 지원
- Enter 를 누르면 선택한 파라미터의 상세 내용을 봅니다

### 스크립트 처리 (TSV 형식)

```bash
x sysctl --tsv
```

TSV 형식으로 출력해 스크립트에 적합합니다:
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## 자주 쓰는 방법

### 메모리 관련 파라미터 보기

```bash
x sysctl fz
# 이어서 입력: memsize
```

`hw.memsize`, `hw.memsize_usable` 같은 메모리 관련 파라미터를 빠르게 찾습니다.

### 시스템 버전 정보 확인하기

```bash
x sysctl | grep kern.osrelease
```

### 모든 파라미터를 파일로 내보내기

```bash
x sysctl --tsv > sysctl_all.txt
```

## 출력 형식 비교

| 형식 | 명령어 | 활용 상황 |
|--------|---------|----------|
| **TUI** | `x sysctl` | 인터랙티브 탐색 |
| **TSV** | `x sysctl --tsv` | 스크립트 처리 |
| **CSV** | `x sysctl --csv` | 스프레드시트 가져오기 |
| **Raw** | `x sysctl --raw` | 원본 형식 |

## 네이티브 sysctl 과 비교

| 기능 | 네이티브 sysctl | x sysctl |
|---------|---------------|----------|
| 인터랙티브 탐색 | ❌ | ✅ TUI 인터페이스 |
| 퍼지 검색 | ❌ | ✅ fzf 지원 |
| 구조화된 출력 | ❌ | ✅ TSV/CSV |
| 모든 파라미터 보기 | `sysctl -a` | `x sysctl --tsv` |

## 주의 사항

- **읽기 전용 모드**: x sysctl 은 주로 파라미터를 보는 용도이며, 수정은 여전히 네이티브 `sysctl` 이 필요합니다
- **권한**: 일부 민감한 파라미터는 root 권한이 있어야 볼 수 있습니다
- **macOS 와 Linux**: 파라미터 이름이 서로 다른데, x sysctl 은 자동으로 맞춰 동작합니다

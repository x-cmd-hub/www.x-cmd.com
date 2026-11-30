---
url: /ko/mod/free/cookbook-3.md
---

# Linux 메모리 모델과 x free 해석

## Linux 메모리 통계의 실체

Linux 커널은 **기회주의적 캐싱** 전략을 씁니다. 가능한 한 빈 메모리를 파일 데이터 캐싱에 쓰고, 애플리케이션이 메모리를 필요로 하면 곧바로 캐시를 해제합니다.

`x free`는 `/proc/meminfo`를 읽어 메모리 개요를 제공합니다:

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## 필드별 의미

| 필드 | 출처 | 설명 |
|-------|--------|-------------|
| **total** | MemTotal | 전체 물리 메모리 |
| **used** | MemTotal - MemFree | 사용 중인 메모리(캐시 포함) |
| **free** | MemFree | 완전히 비어 있는 메모리 |
| **shared** | Shmem | 공유 메모리(tmpfs 등) |
| **buff/cache** | Buffers + Cached | 파일 캐시와 버퍼 |
| **available** | MemAvailable | 커널이 추정한 사용 가능 메모리 |

**핵심 통찰**: `used`가 높다고 메모리 압박이라는 뜻은 아닙니다. `buff/cache`는 언제든 회수할 수 있기 때문입니다.

## 항등식

```
total = used + free
used  = 애플리케이션 + 커널 데이터 + buff/cache
available ≈ free + 회수 가능한 buff/cache
```

`available`은 커널이 추정한 값이라 보통 `free + buff/cache`보다 작습니다. 일부 캐시가 바로 버릴 수 없는 활성 파일 페이지이기 때문입니다.

## macOS 버전과의 차이

macOS 버전은 복잡한 메모리 압축을 다루기 위해 **Detail/vm_stat 이중층 뷰**를 쓰고, Linux 버전은 **단일층 표준 형식**을 유지합니다:

- Linux에는 메모리 압축 메커니즘이 없습니다(compressed 컬럼 없음)
- Linux의 `buff/cache`는 macOS의 `cache + purgeable`에 해당합니다
- Linux는 표준 `free` 명령 형식을 써서 사용자 전환이 쉽습니다

## 색깔 코딩

| 요소 | 색깔 | 의미 |
|---------|-------|---------|
| **Mem:/Swap:** 레이블 | Cyan | 메모리 식별자 |
| **used** | 사용량에 따라 변함 | 80% 초과 빨강, 50-80% 노랑, 50% 미만 초록 |
| **free/available** | 여유에 따라 변함 | 여유 있으면 초록, 부족하면 빨강 |
| **buff/cache** | Green | 회수 가능한 캐시 |

색깔은 절대적인 회수 가능 여부가 아니라 메모리 압박 수준을 나타냅니다.

## 언제 걱정해야 할까

| 상황 | 기준 | 제안 |
|----------|----------|------------|
| 🟢 **양호** | `available` > 전체의 20% | 조치 필요 없음 |
| 🟡 **주의** | `available` < 전체의 10% | 추이를 지켜보기 |
| 🔴 **위험** | `available` < 전체의 5% | 앱을 닫거나 메모리 추가 |

**Swap 사용량**: 적은 사용은 정상이고, 80%를 넘으면 심각한 메모리 부족을 뜻합니다.

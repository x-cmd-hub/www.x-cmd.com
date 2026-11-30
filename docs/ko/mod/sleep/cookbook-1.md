---
url: /ko/mod/sleep/cookbook-1.md
---

# Crontab 없이 예약 작업 | x sleep

주기적으로 실행해야 하는 작업이 있는데 Crontab 설정이 번거롭지 않나요? 문법이 헷갈려서 실수하기 쉽습니다.

`x sleep`은 x-cmd에서 제공하는 반복 작업 도구입니다. **Crontab 필요 없음** - 명령어 하나로 반복 작업을 처리합니다.

## 빠른 시작

```bash
# 5초마다 명령어 실행
x sleep schd -i 5s -- echo "tick"

# 5초마다 명령어 실행, 10회 실행 후 중단
x sleep schd -i 5s -n 10 -- echo "tick"

# 매시간 백업 스크립트 실행
x sleep schd -i 1h -- backup.sh
```

- `Ctrl + C` 를 누르면 반복 작업을 중단합니다.
- 시간 형식: `s`(초), `m`(분), `h`(시간), `d`(일)

## 자주 쓰는 방법

### 활용 시나리오 1: 반복 알림 (25분마다)

```bash
x sleep schd -i 25m -- say "잠깐 쉬어가세요"
```

:::tip
macOS 사용자: `say` 명령어로 잠깐 쉬어보라는 음성 알림을 받을 수 있습니다!
:::

### 활용 시나리오 2: 반복 테스트 (10초마다)

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` 는 5회 실행한 뒤 자동으로 중단하라는 뜻입니다.

### 활용 시나리오 3: 로그 감시 (매초)

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Crontab 와 비교

| 요구 사항 | Crontab | x sleep schd |
|-------------|---------|--------------|
| 5초마다 | ❌ 지원 안 함 | `x sleep schd -i 5s cmd` |
| 1분마다 | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| 1시간마다 | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| 매일 자정 | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## 자주 묻는 질문

### Q: Crontab 과 무엇이 다른가요?

주요 차이:
- **더 간단**: 복잡한 시간 문법을 기억할 필요가 없습니다
- **초 단위**: Crontab 의 최소 단위는 분이지만, schd 는 초를 지원합니다
- **임시 사용**: 설정 파일을 고칠 필요가 없어 임시 작업에 잘 맞습니다
- **중단 가능**: 언제든 Ctrl+C 로 중단할 수 있고, Crontab 은 직접 지워야 합니다

### Q: 창을 닫으면 작업이 멈춥니까?

네, 멈춥니다. `x sleep schd` 는 포그라운드 프로세스로 실행되기 때문에 창을 닫으면 종료됩니다. 백그라운드로 돌리려면 `nohup` 과 함께 쓰면 됩니다:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```

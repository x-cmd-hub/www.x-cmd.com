---
url: /ko/mod/gpu/cookbook-1.md
---

# macOS에서 GPU 부하 확인, 이제 창을 왔다 갔다 하지 않아도 됩니다

macOS에서 GPU 부하를 확인하는 일은 의외로 어렵습니다. System Report에는 하드웨어 정보만 있고, Activity Monitor는 GPU 사용률을 보여 주지 않습니다. 모델을 돌리거나 그래픽을 디버깅할 때 GPU가 실제로 뭔가 하고 있는지 알고 싶을 때가 많지만, 하드웨어 정보와 현재 부하를 한곳에서 볼 수 있는 곳은 없습니다.

`x gpu`는 하드웨어 정보와 실시간 부하를 한 명령으로 합칩니다.

## 빠른 시작

```bash
x gpu          # 하드웨어 정보 + 실시간 부하
```

![x gpu](/ko/image/mod/gpu.1_1.webp)

필요에 따라 쓰는 하위 명령어:

- **`x gpu`**: 하드웨어 정보와 실시간 부하를 한 화면에, 가장 종합적
- **`x gpu info`**: 하드웨어 정보만 — GPU 모델, 코어 수, Metal 버전 등 정적 필드
- **`x gpu stat`**: 실시간 부하만 — GPU 사용률과 메모리 사용량

## 자주 묻는 질문

### Q: GPU 사용률에는 어떤 지표가 포함되나요?

`x gpu stat`은 사용률의 세 가지 차원을 출력합니다. **GPU utilization**(전체 연산 부하), **Renderer utilization**(렌더 파이프라인 부하), **Tiler utilization**(버텍스 처리 부하). GPU 활동을 완전히 판단하려면 셋 다 필요합니다. 하나만 보면 오해를 살 수 있습니다.

### Q: info가 디스플레이 정보를 함께 보여 주는 이유는?

macOS의 `system_profiler SPDisplaysDataType`은 GPU 정보와 디스플레이 정보를 함께 보고합니다. `x gpu info`는 이 구조를 그대로 유지해, GPU 사양과 Metal 지원 기능, 연결된 디스플레이까지 한 명령으로 머신의 전체 그래픽 성능을 평가하기 쉽게 합니다.

### Q: Metal 지원 필드는 실제 성능과 어떤 관계가 있나요?

`raytracing: True`은 하드웨어가 레이 트레이싱 가속을 지원한다는 뜻이지만, 실제 성능은 GPU 모델에 따라 달라집니다. M1의 레이 트레이싱 성능은 M3보다 훨씬 낮습니다. 이런 필드는 성능 평가(얼마나 빠른가)보다 **기능 사용 가능 여부**(돌릴 수 있는가)를 판단하는 데 쓰는 편이 좋습니다. 성능을 보려면 `x gpu stat`의 실시간 사용률을 확인하세요.

### Q: Linux에서 NVIDIA GPU의 사용률 데이터를 읽을 수 없는 이유는?

`x gpu stat`은 Linux에서 `/sys/class/drm/card*/device/`의 `gpu_busy_percent`와 `mem_busy_percent`를 읽습니다. 의존성 패키지가 전혀 없습니다. 다만 NVIDIA의 독점 드라이버(`nvidia` 커널 모듈)는 **DRM 서브시스템을 통해 전체 사용률 데이터를 노출하지 않습니다**. `/sys/class/drm/`에 해당 항목이 없거나 데이터가 비어 있을 수 있습니다.

### Q: 듀얼 GPU 랩톱에서 내장 GPU와 외장 GPU 데이터의 차이는?

Linux 랩톱에는 보통 내장 GPU(Intel/AMD)와 외장 GPU(NVIDIA) 구성이 있습니다. `x gpu`는 `/sys/class/drm/` 아래의 모든 GPU 장치를 나열하지만 다음 점에 유의하세요:

- 내장 GPU의 사용률 데이터는 대체로 완전하고 사용할 수 있습니다
- 외장 GPU의 사용률 데이터는 드라이버 타입에 따라 달라집니다
- 활성 GPU를 전환한 뒤(예: `prime-run`이나 `optimus-manager` 사용)에는 `x gpu info --fresh`로 캐시를 강제로 갱신하세요

---
url: /ko/start/termux-ish.md
---

# Termux와 iSH에 x-cmd 설치하기

🎯 이 문서는 Android의 Termux와 iOS의 iSH 환경에 `x-cmd`를 설치하는 방법을 설명합니다.

:::warning
`x-cmd`의 Android Termux와 iOS iSH 지원은 아직 개발 중입니다.
:::

## 목표

이 작업을 시작한 이유:

1. 어렵습니다
2. 이미 몇몇 사용자가 시도해 보고 관련 이슈에 피드백을 남겨 줬습니다
3. 이런 환경은 성능 문제가 더 두드러지는 편이라 성능을 평가하고 개선하기에 도움이 됩니다

BSD 시스템과 비슷하게, Shell과 AWK로 작성된 대부분의 기능과 TUI 프로그램은 정상적으로 동작합니다. 문제는 주로 특정 바이너리 패키지의 호환성에 몰려 있습니다.

## iOS iSH

iSH는 iOS에서 동작하는 Linux shell 환경으로, App Store에서 내려받을 수 있습니다.

현재 상태:
- `pkg` 설치에 문제가 있습니다
- 성능 문제가 두드러집니다 (iPhone 14 Pro에서도 마찬가지입니다)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

Termux는 Android에서 동작하는 Linux shell 환경으로, Google Play Store에서 내려받을 수 있습니다.

Termux 대응의 시급성에 투표해 주세요: [Termux 지원을 더 늘릴까요?](https://github.com/x-cmd/x-cmd/discussions/218)

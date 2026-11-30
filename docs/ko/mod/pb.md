---
url: /ko/mod/pb.md
---
# x pb

명령줄을 위한 범용 클립보드 유틸리티입니다. macOS (pbcopy/pbpaste),

Windows (clip/powershell), Linux (xclip/xsel/wl-copy), Termux를 지원합니다.

플랫폼을 자동으로 감지하며 SSH 세션에서는 OSC52를 사용합니다.


::: tip
지원: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## 예시

파이프된 내용을 클립보드에 복사합니다(기본값 copy)

```sh
echo "hello" | x pb
```

인수 텍스트를 클립보드에 복사합니다

```sh
x pb c hello world
```

클립보드 내용을 붙여넣습니다

```sh
x pb p
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pb c](/ko/mod/pb/c.md) | 명령줄 출력을 클립보드에 복사 |
| [x pb p](/ko/mod/pb/p.md) | 클립보드의 내용을 명령줄에 붙여넣기 |

---
url: /ko/mod/root/dotconfig.md
---
# x root dotconfig

chezmoi 같은 도구로 쉽게 전역 동기화할 수 있도록 x-cmd 모듈 설정을 ~/.config 로 매핑한다

## 예시

dotconfig 링크를 활성화하고 설정을 ~/.config/x-cmd-cfg 로 옮긴다

```sh
x root dotconfig activate
```

dotconfig 링크의 현재 상태를 확인한다

```sh
x root dotconfig status
```

dotconfig가 활성화되었는지 확인한다

```sh
x root dotconfig isactivated
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | dotconfig 링크를 활성화하여 설정 디렉터리를 ~/.config/x-cmd-cfg 로 옮기고 심볼릭 링크를 만든다 |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | dotconfig 링크가 활성화되었는지 확인한다 |
| [x root dotconfig status](#x-root-dotconfig-status) | dotconfig 링크의 현재 상태를 표시한다 |


### x root dotconfig activate

dotconfig 링크를 활성화하여 설정 디렉터리를 ~/.config/x-cmd-cfg 로 옮기고 심볼릭 링크를 만든다


- **사용법**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

dotconfig 링크가 활성화되었는지 확인한다


- **사용법**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

dotconfig 링크의 현재 상태를 표시한다


- **사용법**:

```sh
x root dotconfig status
```
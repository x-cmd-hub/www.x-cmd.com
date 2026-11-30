---
url: /ko/mod/termux/say.md
---
# x termux say

시스템 음성 엔진을 호출하여 지정된 텍스트를 읽어줍니다.

## 예시

입력한 텍스트를 음성으로 읽어준다

```sh
x termux say <read content>
```

입력한 텍스트를 2배 속도로 음성으로 읽어준다

```sh
x termux say -r 2 <read content>
```

읽기 소리 출력에 미디어 오디오 스트림을 사용하도록 지정합니다.

```sh
x termux say -s MUSIC <read content>
```

## 사용법

```sh
x termux say
```
---
url: /ko/mod/nano.md
---
# x nano

nano 편집기를 필요 시 자동 설치되는 래퍼로 제공합니다. macOS에서는 시스템의 pico가 (nano로 위장된) 감지되면 더 많은 기능을 갖춘 GNU nano로 자동으로 전환합니다. 네이티브 nano 명령줄 인자를 모두 지원합니다.


::: tip 파일의 특정 줄에 커서를 두려면 파일 이름 앞에 행 번호와 '+'를 붙이십시오.
열 번호는 쉼표 뒤에 추가할 수 있습니다.

파일 이름이 '-'이면 nano는 표준 입력에서 데이터를 읽습니다.
:::

::: tip macOS에서 시스템의 "nano"는 실제로 pico이며 nanorc 설정 파일을 로드할 수 없습니다.
이 명령은 pico를 자동으로 감지하고 시스템에 영향을 주지 않으면서 GNU nano를

다운로드하여 직접 사용합니다.
:::


## 예시

nano로 myfile.txt 편집

```sh
x nano myfile.txt
```

파일을 열고 커서를 10번째 줄에 배치

```sh
x nano +10 myfile.txt
```

파일을 열고 커서를 10번째 줄 5번째 열에 배치

```sh
x nano +10,5 myfile.txt
```

nano 문서 및 리소스 링크가 있는 메뉴 열기

```sh
x nano --open
```

## 사용법

```sh
x nano <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `nano` 명령과 옵션을 확장합니다 |

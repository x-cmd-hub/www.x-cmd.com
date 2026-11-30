---
url: /ko/mod/ascii/cookbook-1.md
---

# x ascii - ASCII 아트와 도구

`x ascii` 모듈은 ASCII 관련 작업을 위한 여러 명령어를 제공합니다. ASCII 테이블 조회, ASCII 아트 텍스트 생성, 이미지를 ASCII 아트로 변환, ASCII 선 그래프 그리기, Mermaid 다이어그램 렌더링, ASCII 아트 불꽃놀이 시뮬레이션까지 다룹니다.

## ASCII 테이블 조회

`table` 하위 명령어로 ASCII 테이블을 조회합니다. 여러 출력 형식을 지원하며, 필요에 따라 특정 문자 범위로 걸러낼 수도 있습니다.

::::ul
::: li ASCII 테이블을 CSV 로 출력하기

```bash
# ASCII 테이블을 CSV 형식으로 출력
x ascii table --csv
```

:::
::: li 소문자 코드 목록 보기

```bash
# 모든 소문자의 ASCII 코드 목록
x ascii table lower
```

:::
::: li Ctrl-A 조회하기

```bash
# Ctrl-A 의 ASCII 코드 반환
x ascii table ^A
```

:::
::: li `0x11` 조회하기

```bash
# 0x11 의 ASCII 코드 반환
x ascii table 0x11
```

:::
::::

## ASCII 아트 텍스트 만들기

`cfonts` (또는 `cfont`) 하위 명령어는 텍스트를 ASCII 아트로 바꿉니다. 글꼴, 색상, 배경색, 글자 정렬을 직접 지정할 수 있습니다.

::::ul
::: li `x-cmd` 를 ASCII 아트로 렌더링하기

```bash
# "x-cmd" 문자열을 ASCII 아트로 변환
x ascii cfont x-cmd
```

:::
::: li `red,blue` 그라디언트 적용하기

```bash
# "x-cmd" 를 빨강-파랑 그라디언트 ASCII 아트로 변환
x ascii cfont x-cmd -g red,blue
```

:::
::: li 빨간 배경에 가운데 정렬하기

```bash
# "x-cmd" 를 빨간 배경에 가운데 정렬된 ASCII 아트로 변환
x ascii cfont x-cmd -a center -b red
```

:::
::::

## 이미지를 ASCII 아트로 변환하기

`imagec` 하위 명령어는 `ascii-image-converter` 로 이미지를 ASCII 아트로 변환합니다. 이미지 파일 경로를 인자로 넘겨야 합니다.

::::ul
::: li 이미지를 ASCII 아트로 변환하기

```bash
# 이미지를 ASCII 아트로 변환 (<image_path> 를 실제 경로로 바꾸세요)
x ascii imagec <image_path>
```

:::
::::

::: tip
`<image_path>` 를 실제 이미지 파일 경로로 바꾸세요. PNG, JPG, GIF 같은 일반적인 형식을 지원합니다.
:::

## ASCII 선 그래프 그리기

`graph` 하위 명령어는 입력 데이터를 바탕으로 ASCII 선 그래프를 그립니다. 입력 데이터는 보통 `seq` 명령어가 만들어내는 것처럼 값 한 줄로 이루어집니다.

::::ul
::: li 간단한 ASCII 선 그래프

```bash
# 간단한 ASCII 선 그래프 그리기
seq 1 10 | x ascii graph
```

:::
::::

## Mermaid 다이어그램 렌더링하기

`mermaid` 하위 명령어는 터미널에서 Mermaid 다이어그램을 렌더링합니다. Mermaid 코드를 입력으로 넘겨야 합니다.

::: tip
Mermaid 코드는 보통 파이프로 명령어에 넘깁니다. 예를 들면:
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## ASCII 아트 불꽃놀이 시뮬레이션하기

`firework` 하위 명령어는 `firework-rs` 를 내려받아 실행해 ASCII 아트 불꽃놀이를 흉내 냅니다. 원하는 데모 효과를 골라 쓸 수 있습니다.

::::ul
::: li 불꽃놀이 데모 1

```bash
# 데모 1 로 ASCII 아트 불꽃놀이 표시
x ascii firework -d 1
```

:::
::::

::: warning
불꽃놀이 프로그램을 끝내려면 `esc` 키를 누르세요
:::

## 요약

`x ascii` 모듈은 다양한 ASCII 아트 작업을 편하게 만들고 다루게 하는 풍부한 도구 모음을 제공합니다. 간단한 ASCII 코드 조회부터 복잡한 이미지 변환과 불꽃놀이 시뮬레이션까지, 편리한 명령줄 인터페이스를 갖추고 있습니다.

자세한 내용은 [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) 를 방문해 보세요.

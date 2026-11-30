---
url: /ko/mod/jina/reader.md
---
# x jina reader

웹사이트 데이터를 가져옵니다

## 예시

x-cmd 웹사이트의 내용을 가져와 Markdown 형식으로 반환합니다

```sh
x jina reader https://x-cmd.com
```

x-cmd 웹사이트의 내용을 가져와 HTML 형식으로 반환합니다

```sh
x jina reader --html https://x-cmd.com
```

로컬이나 서버의 캐시를 사용하지 않고 x-cmd 웹사이트의 내용을 가져옵니다

```sh
x jina reader --nocache https://x-cmd.com
```

## 사용법

```sh
x jina reader|r [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 URL |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--html` | 결과를 html 형식으로 출력합니다 |
| `--txt` | 결과를 txt 형식으로 출력합니다 |
| `--md` | 결과를 markdown 형식으로 출력합니다 |
| `--nocache` | 로컬 및 서버 캐시를 사용하지 않음 |
| `--screenshot` | 스크린샷을 출력합니다 |
| `--imagecaption` | 웹사이트에 있는 이미지의 내용을 설명합니다 |

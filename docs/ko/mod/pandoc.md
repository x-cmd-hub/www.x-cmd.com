---
url: /ko/mod/pandoc.md
---
# x pandoc

pandoc은 Markdown, HTML, PDF 등 다양한 형식 간에 파일을 변환할 수 있는 오픈 소스 문서 변환 도구입니다.

이 모듈은 현재 환경의 pandoc 명령을 우선 사용하며, 찾을 수 없으면 pandoc을 자동으로 다운로드하여 사용하도록 돕습니다.

## 예시

Markdown 파일을 HTML 파일로 변환

```sh
x pandoc -s input.md -o output.html
```

웹 페이지를 markdown로 변환

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

지원되는 모든 입력 형식 나열

```sh
x pandoc --list-input-formats
```

`pandoc --help` 명령과 동일

```sh
x pandoc -- -help
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pandoc --](/ko/mod/pandoc/--.md) | 'pandoc' 명령을 직접 실행 |

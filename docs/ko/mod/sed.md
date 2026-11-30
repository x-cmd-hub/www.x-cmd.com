---
url: /ko/mod/sed.md
---
# x sed

sed (Stream Editor)는 대량의 텍스트를 스트리밍 방식으로 처리할 수 있는 강력한 텍스트 처리 도구입니다. 파일 내용의 검색, 교체, 삽입, 삭제 등의 작업에 적합합니다.

이 모듈은 주로 fzf를 이용하여 텍스트 내용의 변경 사항을 대화형으로 미리 보고, 식 변경에 따른 효과를 동적으로 확인하며 텍스트 내용의 상황별 차이를 보여줄 수 있도록 합니다.

fzf 미리보기 창에서는 단축키 `ctrl-s`를 사용하여 diff를 활용하고 텍스트 내용 안의 상황별 차이를 확인할 수 있습니다.

## 예시

예: 식을 이용한 텍스트 검색 및 치환 효과를 대화형으로 확인

```sh
x sed <test.txt
```

예: fzf를 사용하여 test.txt 파일의 변경 사항 미리 보기

```sh
x sed --fzfapp test.txt
```

예: 'world'를 'universe'로 바꾸기

```sh
echo "hello world" | x sed 's/world/universe/'
```

예: 파일의 모든 'foo'를 'bar'로 전체 교체

```sh
x sed 's/foo/bar/g' file.txt
```

예: 파일의 2번째 줄부터 5번째 줄까지 출력

```sh
x sed -n '2,5p' file.txt
```

예: pattern을 포함하는 줄 삭제

```sh
x sed '/pattern/d' file.txt
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x sed --fzfapp](/ko/mod/sed/--fzfapp.md) | fzf를 사용하여 sed에 대화형 APP 제공 |
| [x sed --cmd](/ko/mod/sed/--cmd.md) | sed 명령을 직접 실행 |

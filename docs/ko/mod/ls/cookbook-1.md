---
url: /ko/mod/ls/cookbook-1.md
---

# x ls - 디렉터리나 아카이브 내용 보기

## 현재 디렉터리 내용 보기

`x ls`는 현재 디렉터리나 특정 경로의 내용을 빠르게 볼 수 있게 하는 인터랙티브 앱을 제공합니다. 디버깅 중에 디렉터리 내용을 자주 확인해야 하는 상황에 특히 적합합니다.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/ko/image/mod/ls.1_1.webp)

![x ls (2)](/ko/image/mod/ls.1_2.webp)

인터랙티브 앱에서:
- 키보드 단축키로 서로 다른 디렉터리를 빠르게 오가며 파일과 기본 정보를 볼 수 있습니다.
- 파일이나 디렉터리를 선택하고 Enter 키를 누르면 디렉터리 변경, 파일 삭제 등 다음 단계의 빠른 동작 메뉴가 나타납니다.

## PATH 디렉터리 내용 보기

어떤 상황에서는 환경 변수 설정을 분석하거나 명령이 제대로 실행되는지 점검하기 위해, 시스템의 PATH 환경 변수가 알려 주는 디렉터리들을 봐야 할 수 있습니다.

다음 명령을 실행하면 PATH 환경 변수가 알려 주는 디렉터리와 그 내용을 보는 인터랙티브 앱이 열립니다.

```sh
x ls :path
```

![x ls :path](/ko/image/mod/ls.1_3.webp)

## 아카이브 내용 보기

`x ls`는 압축을 풀지 않고 아카이브 파일 구조를 빠르게 나열하는 기능도 제공합니다. 아카이브 내용을 확인하거나 압축 파일이 정상인지 확인해야 할 때 유용합니다.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/ko/image/mod/ls.1_4.webp)

::: tip
.zip, .tar.gz 같은 흔한 아카이브 형식을 지원합니다
:::

---
[More] ls 모듈에 대해 더 알고 싶다면 x-cmd 공식 웹사이트를 방문하세요 - x-cmd.com/mod/ls

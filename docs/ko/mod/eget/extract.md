---
url: /ko/mod/eget/extract.md
---
# x eget extract

로컬 아카이브에서 바이너리를 추출한다

## 예시

현재 디렉터리로 추출한다

```sh
x eget extract ./rg-14.1.0.tar.gz
```

지정된 디렉터리로 추출한다

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

이름 glob 으로 특정 파일을 추출한다

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

아카이브의 모든 내용을 추출한다

```sh
x eget extract --all ./archive.tar.gz
```

## 사용법

```sh
x eget extract
```
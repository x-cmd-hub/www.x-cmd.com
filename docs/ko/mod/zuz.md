---
url: /ko/mod/zuz.md
---
# x zuz

이 모듈은 tar, gz, xz, 7z, zst, zip, bz, Z, rar(해제만) 등 여러 압축 해제 형식을 지원합니다. 시스템 소프트웨어를 우선 사용하며, 사용할 수 없으면 필요한 소프트웨어(7zip, zstd 등)를 자동으로 다운로드합니다.


::: tip 압축과 해제는 자주 사용되므로, x-cmd 는 두 개의 별칭도 제공합니다:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## 예시

지정된 파일 또는 폴더를 지정된 형식의 압축 파일로 압축합니다.

```sh
x z <file name>.<Compression format> <file or folder>
```

지정된 압축 파일을 지정된 디렉터리에 풉니다. 기본값은 현재 디렉터리입니다.

```sh
x uz <Compressed file name> <Target directory>
```

지정된 파일을 풉니다. 소스 파일을 삭제

```sh
x uzr <Compressed file name>
```

test.tar.gz 파일에 포함된 파일을 나열합니다

```sh
x zuz ls <Compressed file name>
```
![zuz 밈 이미지](https://imgs.xkcd.com/comics/tar.png)

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x zuz z](/ko/mod/zuz/z.md) | 파일 압축 |
| [x zuz uz](/ko/mod/zuz/uz.md) | 파일 압축 해제 |
| [x zuz uzr](/ko/mod/zuz/uzr.md) | 파일을 압축 해제한 후 원본 파일을 삭제한다 |
| [x zuz ls](/ko/mod/zuz/ls.md) | 압축 파일 내부의 파일을 나열한다 |
| [x zuz show](/ko/mod/zuz/show.md) | zuz 가 지원하는 파일 형식 보기 |

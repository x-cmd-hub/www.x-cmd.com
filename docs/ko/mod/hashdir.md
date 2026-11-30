---
url: /ko/mod/hashdir.md
---
# x hashdir

모든 파일과 하위 디렉터리를 재귀적으로 순회하여 디렉터리 내용의 암호화

해시를 계산합니다. 출력에는 각 파일의 해시 값과 상대 경로가 포함되므로,

디렉터리 무결성을 확인하거나 시간에 따른 변경 사항을 감지할 수 있습니다.



알고리즘을 지정하지 않으면 기본값은 MD5입니다.


::: tip 출력 형식: "&lt;해시&gt; &lt;상대 경로&gt;"
디렉터리는 해시 없이 경로만 표시합니다

파일은 알파벳순으로 정렬되어 출력이 일관됩니다
:::


## 예시

예시: 디렉터리 내용의 MD5 해시 계산 (기본 알고리즘)

```sh
x hashdir /path/to/dir
```

예시: 디렉터리의 MD5 해시 계산

```sh
x hashdir --md5 /path/to/dir
```

예시: 디렉터리의 SHA1 해시 계산

```sh
x hashdir --sha1 /path/to/dir
```

예시: 디렉터리의 SHA256 해시 계산

```sh
x hashdir --sha256 /path/to/dir
```

예시: 디렉터리의 SHA384 해시 계산

```sh
x hashdir --sha384 /path/to/dir
```

예시: 디렉터리의 SHA512 해시 계산

```sh
x hashdir --sha512 /path/to/dir
```

예시: 디렉터리 해시를 파일로 저장하여 나중에 비교

```sh
x hashdir --sha1 ./project > project.sha1
```

예시: 현재 디렉터리 해시를 예상 값과 비교

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

예시: 버전 관리를 위한 기준 해시 생성

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

예시: web 디렉터리의 SHA512 해시 계산

```sh
x hashdir --sha512 /var/www
```

예시: 설정 디렉터리의 해시 계산

```sh
x hashdir --sha256 /etc/nginx
```

예시: 현재 디렉터리 해시를 파일 이름순으로 정렬해 나열

```sh
x hashdir --md5 . | sort
```

예시: 백업 디렉터리 해시를 계산하고 저장

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

예시: 소스 디렉터리와 배포 디렉터리 비교

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

예시: git에서 디렉터리 변경 사항 추적

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## 사용법

```sh
x hashdir [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--md5` |  | MD5 알고리즘으로 디렉터리 해시 계산 (기본값) |
| `--sha1` |  | SHA1 알고리즘으로 디렉터리 해시 계산 |
| `--sha256` |  | SHA256 알고리즘으로 디렉터리 해시 계산 |
| `--sha384` |  | SHA384 알고리즘으로 디렉터리 해시 계산 |
| `--sha512` |  | SHA512 알고리즘으로 디렉터리 해시 계산 |

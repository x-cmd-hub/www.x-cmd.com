---
url: /ko/mod/hash.md
---
# x hash

파일 또는 표준 입력에 대한 암호화 해시 체크섬을 계산합니다.

MD5, SHA1, SHA256, SHA384, SHA512 알고리즘을 지원합니다.

사용 가능한 시스템 도구(md5sum, sha1sum, shasum 등)를 자동으로 감지하고

필요하면 cosmo 도구로 대체합니다.



assert(출력 포함) 또는 match(무음, 스크립트용)를 사용하여 파일 무결성을 검증할 수 있습니다.


::: tip 지원 알고리즘:
- md5: 16진수 32자 (128비트)
- sha1: 16진수 40자 (160비트)
- sha256: 16진수 64자 (256비트)
- sha384: 16진수 96자 (384비트)
- sha512: 16진수 128자 (512비트)



사람이 읽기 쉬운 검증 출력에는 "assert"를 사용하세요.

스크립트에는 "match"를 사용하세요 (0/1/2 반환, 출력 없음).

"verify"는 "assert"의 별칭입니다.
:::


## 예시

예: file.txt의 SHA1 해시를 계산합니다

```sh
x hash file.txt
```

예: 파일의 MD5 해시를 계산합니다

```sh
x hash md5 file.txt
```

예: 파일의 SHA1 해시를 계산합니다

```sh
x hash sha1 file.txt
```

예: 파일의 SHA256 해시를 계산합니다

```sh
x hash sha256 file.txt
```

예: 파일의 SHA384 해시를 계산합니다

```sh
x hash sha384 file.txt
```

예: 파일의 SHA512 해시를 계산합니다

```sh
x hash sha512 file.txt
```

예: 파일의 모든 해시 유형(MD5/SHA1/SHA256/SHA384/SHA512) 출력

```sh
x hash info file.txt
```

예: 파이프 입력 텍스트의 해시를 계산합니다

```sh
echo "hello" | x hash
```

예: 개행이 없는 문자열의 SHA256 계산

```sh
echo -n "password" | x hash sha256
```

예: 여러 .txt 파일의 MD5 계산

```sh
x hash md5 *.txt
```

예: 여러 파일 유형의 SHA256 계산

```sh
x hash sha256 *.py *.sh
```

예: 파일 MD5 해시 단언 (일치/불일치 메시지 표시)

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

예: 파일 해시 검증 (assert의 별칭)

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

예: 파일 해시를 조용히 비교 (일치 시 0, 불일치 시 1 반환, 스크립트용)

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

예: 파일 해시가 예상한 값과 달라졌는지 확인

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

예: 다운로드한 ISO 파일의 무결성 검증

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

예: 더 빠른 성능을 위해 cosmo 해시 도구 설치

```sh
x hash speedup
```

예: 감사를 위해 시스템 파일의 해시 계산

```sh
x hash md5 /etc/passwd
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hash md5](/ko/mod/hash/md5.md) | MD5 해시 합 계산 (128비트, 16진수 32자) |
| [x hash sha1](/ko/mod/hash/sha1.md) | SHA1 해시 합 계산 (160비트, 16진수 40자) |
| [x hash sha256](/ko/mod/hash/sha256.md) | SHA256 해시 합 계산 (256비트, 16진수 64자) |
| [x hash sha384](/ko/mod/hash/sha384.md) | SHA384 해시 합 계산 (384비트, 16진수 96자) |
| [x hash sha512](/ko/mod/hash/sha512.md) | SHA512 해시 합 계산 (512비트, 16진수 128자) |
| [x hash info](/ko/mod/hash/info.md) | 파일의 모든 해시 유형(MD5, SHA1, SHA256, SHA384, SHA512) 출력 |
| [x hash assert](/ko/mod/hash/assert.md) | 파일 해시를 예상 값과 대조합니다 (길이로부터 알고리즘을 자동 감지). 일치/불일치를 로그 출력으로 표시합니다. 일치 시 0, 불일치 시 1을 반환합니다. "verify"는 "assert"의 별칭입니다. |
| [x hash match](/ko/mod/hash/match.md) | 파일 해시를 예상 값과 조용히 비교합니다 (스크립트용). 일치 시 0, 불일치 시 1, 알고리즘을 알 수 없으면 2를 반환합니다. 출력 없음. |
| [x hash speedup](/ko/mod/hash/speedup.md) | 더 빠른 성능을 위해 cosmo 해시 도구 설치 |

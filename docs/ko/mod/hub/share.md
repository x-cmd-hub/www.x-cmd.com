---
url: /ko/mod/hub/share.md
---
# x hub share

클라우드 파일의 공유 링크를 관리합니다(기본값은 생성).

파일 이름이 .zip으로 끝나면 백엔드가 자동으로 압축을 풀어 여러 파일 공유를 만들고, 그렇지 않으면 단일 파일 공유를 만듭니다.

## 예시

클라우드 파일 me:demo/example.txt 에 영구 공유 링크 만들기

```sh
x hub share demo/example.txt
```

클라우드 파일 me:demo/example.txt 에 1시간 유효한 공유 링크 만들기

```sh
x hub share --expires 3600 demo/example.txt
```

클라우드 파일 me:demo/example.txt 에 비밀번호로 보호된 공유 링크 만들기

```sh
x hub share --password <password> demo/example.txt
```

로컬 파일 ./local.txt 을 직접 업로드해 공유 만들기(클라우드 파일 라이브러리에 저장되지 않음)

```sh
x hub share --file ./local.txt
```

로컬 이미지를 직접 업로드하고 album/photo.jpg 를 URL 표시 경로로 사용

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

클라우드 zip 파일에 대한 여러 파일 공유 링크 만들기(백엔드가 .zip 확장자를 기준으로 자동 압축 해제)

```sh
x hub share <path/to/archive.zip>
```

로컬 site.zip 을 직접 업로드하고 자동으로 압축 해제해 여러 파일 공유 링크 만들기

```sh
x hub share --file ./site.zip
```

zip 을 직접 업로드하고 main.html 을 진입 파일로 지정한 뒤, 같은 이름의 기존 폴더를 강제로 덮어씁니다

```sh
x hub share --file ./site.zip --entry main.html --force
```

## 사용법

```sh
x hub share [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 클라우드 파일 경로(참조 모드) |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | 모든 공유 링크 나열 |
| [x hub share rm](#x-hub-share-rm) | 공유 링크 삭제 |
| [x hub share update](#x-hub-share-update) | 공유 링크 설정 업데이트 |


### x hub share ls

모든 공유 링크 나열


- **예시**:

모든 공유 링크 나열

```sh
x hub share ls
```

모든 공유 링크를 JSON 형식으로 나열

```sh
x hub share ls --json
```

지정된 공간에 속한 공유 링크 나열

```sh
x hub share ls --space <name>
```

- **사용법**:

```sh
x hub share ls
```

### x hub share rm

공유 링크 삭제


- **예시**:

공유 링크 &lt;fileId&gt; 삭제

```sh
x hub share rm <fileId>
```

- **사용법**:

```sh
x hub share rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 ID |


### x hub share update

공유 링크 설정 업데이트


- **예시**:

공유 링크 &lt;fileId&gt;에 로그인이 필요하도록 설정

```sh
x hub share update --require-login <fileId>
```

공유 링크 &lt;fileId&gt;의 만료를 1시간으로 초기화

```sh
x hub share update --expires 3600 <fileId>
```

공유 링크 &lt;fileId&gt;의 접근 비밀번호 설정

```sh
x hub share update --password <password> <fileId>
```

공유 링크 &lt;fileId&gt;의 접근 비밀번호 제거

```sh
x hub share update --remove-password <fileId>
```

- **사용법**:

```sh
x hub share update <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 ID |

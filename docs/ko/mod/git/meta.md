---
url: /ko/mod/git/meta.md
---
# x git meta

git 메타 정보 조회기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x git meta info](#x-git-meta-info) | 현재 git 저장소의 메타 정보 출력 |
| [x git meta size](#x-git-meta-size) | 현재 git 메타 크기 출력 |
| [x git meta id](#x-git-meta-id) | 객체 해시 ID 출력 |
| [x git meta branch](#x-git-meta-branch) | 현재 브랜치 이름 출력 |
| [x git meta tag](#x-git-meta-tag) | 현재 HEAD의 git 태그 이름 출력 |
| [x git meta name](#x-git-meta-name) | 메타 설정 이름 출력 |
| [x git meta owner](#x-git-meta-owner) | 설정된 origin 소유자 출력 |
| [x git meta path](#x-git-meta-path) | 설정된 origin 저장소 경로 출력 |
| [x git meta url](#x-git-meta-url) | 설정된 origin URL 출력 |
| [x git meta root](#x-git-meta-root) | 메타 루트 경로 출력 |
| [x git meta config](#x-git-meta-config) | 설정 내용 표시 |
| [x git meta sizetop](#x-git-meta-sizetop) | git 메타 크기 출력 |
| [x git meta lastfetch](#x-git-meta-lastfetch) | 마지막 fetch 시각 출력 |
| [x git meta lastmodified](#x-git-meta-lastmodified) | 마지막 수정 시각 출력 |
| [x git meta sincelastfetch](#x-git-meta-sincelastfetch) | 현재 시각과 마지막 fetch 시각 사이의 간격 출력 |
| [x git meta sincelastmodified](#x-git-meta-sincelastmodified) | 현재 시각과 마지막 수정 시각 사이의 간격 출력 |
| [x git meta isclean](#x-git-meta-isclean) | 저장소가 깨끗한지 여부를 출력 |
| [x git meta commit](#x-git-meta-commit) | 모든 커밋 출력 |
| [x git meta blob](#x-git-meta-blob) | blob 객체를 출력 |


### x git meta info

현재 git 저장소의 메타 정보 출력


- **사용법**:

```sh
x git meta info
```

### x git meta size

현재 git 메타 크기 출력


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x git meta size -H](#x-git-meta-size-h) | git 메타 크기를 사람이 읽기 쉬운 형식으로 출력 |


### x git meta size -H

git 메타 크기를 사람이 읽기 쉬운 형식으로 출력


- **사용법**:

```sh
x git meta size -H
```

### x git meta id

객체 해시 ID 출력


- **사용법**:

```sh
x git meta id <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 객체를 지정합니다. 기본값은 HEAD |


### x git meta branch

현재 브랜치 이름 출력


- **사용법**:

```sh
x git meta branch
```

### x git meta tag

현재 HEAD의 git 태그 이름 출력


- **사용법**:

```sh
x git meta tag
```

### x git meta name

메타 설정 이름 출력


- **사용법**:

```sh
x git meta name
```

### x git meta owner

설정된 origin 소유자 출력


- **사용법**:

```sh
x git meta owner
```

### x git meta path

설정된 origin 저장소 경로 출력


- **사용법**:

```sh
x git meta path
```

### x git meta url

설정된 origin URL 출력


- **사용법**:

```sh
x git meta url
```

### x git meta root

메타 루트 경로 출력


- **사용법**:

```sh
x git meta root
```

### x git meta config

설정 내용 표시


- **사용법**:

```sh
x git meta config
```

### x git meta sizetop

git 메타 크기 출력


- **사용법**:

```sh
x git meta sizetop
```

### x git meta lastfetch

마지막 fetch 시각 출력


- **사용법**:

```sh
x git meta lastfetch
```

### x git meta lastmodified

마지막 수정 시각 출력


- **사용법**:

```sh
x git meta lastmodified
```

### x git meta sincelastfetch

현재 시각과 마지막 fetch 시각 사이의 간격 출력


- **사용법**:

```sh
x git meta sincelastfetch
```

### x git meta sincelastmodified

현재 시각과 마지막 수정 시각 사이의 간격 출력


- **사용법**:

```sh
x git meta sincelastmodified
```

### x git meta isclean

저장소가 깨끗한지 여부를 출력


- **사용법**:

```sh
x git meta isclean
```

### x git meta commit

모든 커밋 출력


- **사용법**:

```sh
x git meta commit
```

### x git meta blob

blob 객체를 출력


- **사용법**:

```sh
x git meta blob
```
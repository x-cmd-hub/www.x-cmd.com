---
url: /ko/mod/hub/file.md
---
# x hub file

파일 관리 — 클라우드 파일 업로드, 다운로드 및 보기

## 예시

클라우드의 현재 사용자 &lt;path&gt; 폴더에 있는 모든 파일 나열하기

```sh
x hub file ls <path>
```

클라우드의 사용자 &lt;username&gt;의 &lt;path&gt; 파일 내용 보기

```sh
x hub file cat [<username>:]<path>
```

https://example.com/example.txt 링크를 클라우드 파일 me:demo로 변환하기

```sh
x hub file link https://example.com/example.txt demo
```

로컬 파일 &lt;local path&gt;을(를) 클라우드 &lt;remote path&gt;에 업로드하기

```sh
x hub file put <local path> <remote path>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | 클라우드의 현재 사용자 지정 폴더에 있는 모든 파일 또는 디렉터리 나열하기, 기본값은 루트 디렉터리 |
| [x hub file ll](#x-hub-file-ll) | 현재 사용자의 클라우드 지정 폴더에 있는 모든 파일 또는 디렉터리를 나열하고 확장 파일 메타데이터를 표 형식으로 표시하기. |
| [x hub file cat](#x-hub-file-cat) | 클라우드 파일 내용 보기 |
| [x hub file put](#x-hub-file-put) | 파일을 클라우드에 업로드하기, 기본값은 비공개 파일 |
| [x hub file get](#x-hub-file-get) | 클라우드 파일을 로컬로 다운로드하기, 기본값은 현재 디렉터리 |
| [x hub file link](#x-hub-file-link) | url 링크를 클라우드 파일로 변환하기 |
| [x hub file which](#x-hub-file-which) | 로컬 캐시에서 경로를 가져와 출력하기, 기본 캐시는 1시간 |
| [x hub file rm](#x-hub-file-rm) | 클라우드 파일 삭제하기 |
| [x hub file update](#x-hub-file-update) | 로컬 캐시 파일을 업데이트합니다. |


### x hub file ls

클라우드의 현재 사용자 지정 폴더에 있는 모든 파일 또는 디렉터리 나열하기, 기본값은 루트 디렉터리


- **예시**:

클라우드의 현재 사용자 &lt;path&gt; 폴더에 있는 모든 파일 또는 디렉터리 나열하기

```sh
x hub file ls <path>
```

클라우드의 현재 사용자 &lt;path&gt; 폴더에 있는 모든 파일 또는 디렉터리를 재귀적으로 나열하고 확장 파일 메타데이터를 테이블로 표시하기

```sh
x hub file ls -R -l <path>
```

클라우드의 현재 사용자 루트 디렉터리에 있는 모든 파일 또는 디렉터리 나열하고 확장 파일 메타데이터를 테이블로 표시하기

```sh
x hub file ls -l
```

- **사용법**:

```sh
x hub file ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 폴더 경로 지정하기 |


### x hub file ll

현재 사용자의 클라우드 지정 폴더에 있는 모든 파일 또는 디렉터리를 나열하고 확장 파일 메타데이터를 표 형식으로 표시하기.


- **사용법**:

```sh
x hub file ll
```

### x hub file cat

클라우드 파일 내용 보기


- **사용법**:

```sh
x hub file cat <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 경로 |


### x hub file put

파일을 클라우드에 업로드하기, 기본값은 비공개 파일


- **예시**:

로컬 파일 example.txt을(를) 클라우드 me:example.txt에 업로드하고 공개 파일로 설정하기

```sh
x hub file put --public example.txt
```

로컬 파일 example.txt을(를) 클라우드 me:demo/example.txt에 업로드하기

```sh
x hub file put example.txt demo/
```

로컬 파일 example.txt을(를) 클라우드 me:demo에 업로드하기

```sh
x hub file put example.txt demo
```

- **사용법**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 로컬 파일 경로 |
| `#2` | 클라우드 파일 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--force`, `-f` | 파일이 이미 있어도 강제로 업로드하기 |
| `--public` | 공개 파일로 설정하기 |


### x hub file get

클라우드 파일을 로컬로 다운로드하기, 기본값은 현재 디렉터리


- **예시**:

클라우드 파일 me:demo/example.txt을(를) 로컬 example.txt로 다운로드하기, 로컬 경로를 지정하지 않으면 기본값은 현재 디렉터리

```sh
x hub file download demo/example.txt
```

클라우드 파일 me:demo/example.txt을(를) 로컬 example.txt로 다운로드하기

```sh
x hub file download demo/example.txt example.txt
```

클라우드 파일 me:demo/example.txt을(를) 로컬 /tmp/example.txt로 다운로드하기, 로컬 파일이 이미 있으면 덮어씁니다

```sh
x hub file download -f demo/example.txt /tmp/
```

- **사용법**:

```sh
x hub file get|download <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 클라우드 파일 경로 |
| `#2` | 로컬 파일 경로 |


### x hub file link

url 링크를 클라우드 파일로 변환하기


- **예시**:

https://example.com/example.txt 링크를 클라우드 파일 me:demo로 변환하기

```sh
x hub file link https://example.com/example.txt demo
```

- **사용법**:

```sh
x hub file link <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | url 링크 지정하기(http/https 지원)<br>`http://` &#124; `https://` |
| `#2` | 클라우드 파일 경로 지정하기 |


### x hub file which

로컬 캐시에서 경로를 가져와 출력하기, 기본 캐시는 1시간


- **사용법**:

```sh
x hub file which <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` |  |


### x hub file rm

클라우드 파일 삭제하기


- **사용법**:

```sh
x hub file rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` |  |


### x hub file update

로컬 캐시 파일을 업데이트합니다.


- **사용법**:

```sh
x hub file update <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업데이트해야 하는 파일 이름입니다. |

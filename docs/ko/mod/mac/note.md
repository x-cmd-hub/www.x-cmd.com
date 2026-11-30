---
url: /ko/mod/mac/note.md
---
# x mac note

Apple Notes를 위한 명령줄 인터페이스


::: tip
처음 실행할 때 권한 문제가 발생하면 [시스템 설정] &gt; [개인정보 보호 및 보안] &gt; [자동화]로 이동하여 터미널 앱(Terminal, iTerm, x, Alfred 등)이 메모 앱에 접근하도록 허용하세요.
:::


## 예시

note1 이라는 이름의 메모 추가

```sh
x mac note add note1
```

note1 이라는 이름의 메모 열기

```sh
x mac note open note1
```

note1 이라는 이름의 메모 삭제

```sh
x mac note rm note1
```

모든 Apple Notes 메모 나열

```sh
x mac note ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Apple Notes의 모든 메모 나열 |
| [x mac note get](#x-mac-note-get) | 특정 메모의 자세한 정보 가져오기 |
| [x mac note open](#x-mac-note-open) | 이름으로 메모 열기 |
| [x mac note open_new](#x-mac-note-open-new) | 새 빈 메모 열기 |
| [x mac note add](#x-mac-note-add) | 새 메모 추가 |
| [x mac note add_folder](#x-mac-note-add-folder) | 새 폴더 추가 |
| [x mac note rm](#x-mac-note-rm) | 이름으로 메모 삭제 |
| [x mac note rm_folder](#x-mac-note-rm-folder) | 이름으로 폴더 삭제 |


### x mac note ls

Apple Notes의 모든 메모 나열


- **사용법**:

```sh
x mac note ls
```

### x mac note get

특정 메모의 자세한 정보 가져오기


- **예시**:

제목이 "note1"인 메모의 자세한 정보 가져오기

```sh
x mac re get "note1"
```

- **사용법**:

```sh
x mac note get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 메모 제목 |


### x mac note open

이름으로 메모 열기


- **예시**:

note1 이라는 이름의 메모 열기

```sh
x mac note open note1
```

- **사용법**:

```sh
x mac note open|open_note <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 메모 이름 |


### x mac note open_new

새 빈 메모 열기


- **사용법**:

```sh
x mac note open_new
```

### x mac note add

새 메모 추가


- **예시**:

note1 이라는 이름의 메모 추가

```sh
x mac note add note1
```

x-cmd 폴더에 note1 이라는 이름의 메모 추가

```sh
x mac note add x-cmd note1
```

x-cmd 폴더 내의 mac 하위 폴더에 note1 이라는 이름의 메모 추가

```sh
x mac note add x-cmd mac note1
```

- **사용법**:

```sh
x mac note add <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 상위 폴더 이름 |
| `#2` | 하위 폴더 이름 |
| `#3` | 메모 이름 |


### x mac note add_folder

새 폴더 추가


- **예시**:

x-cmd 라는 이름의 폴더 추가

```sh
x mac note add_folder x-cmd
```

x-cmd 폴더에 mac 이라는 이름의 하위 폴더 추가

```sh
x mac note add_folder x-cmd mac
```

- **사용법**:

```sh
x mac note add_folder <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 폴더 이름 |
| `#2` | 하위 폴더 이름 |


### x mac note rm

이름으로 메모 삭제


- **예시**:

note1 이라는 이름의 메모 삭제

```sh
x mac note rm note1
```

x-cmd 폴더에서 "note1" 이라는 이름의 메모 삭제

```sh
x mac note rm x-cmd note1
```

x-cmd 폴더의 mac 하위 폴더에 있는 note1 메모 삭제

```sh
x mac note rm x-cmd mac note1
```

- **사용법**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 상위 폴더 이름 |
| `#2` | 하위 폴더 이름 |
| `#3` | 메모 이름 |


### x mac note rm_folder

이름으로 폴더 삭제


- **예시**:

x-cmd 폴더 삭제

```sh
x mac note rm_folder x-cmd
```

x-cmd 폴더 내의 mac 하위 디렉터리 삭제

```sh
x mac note rm_folder x-cmd mac
```

- **사용법**:

```sh
x mac note rm_folder <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 폴더 이름 |
| `#2` | 하위 폴더 이름 |

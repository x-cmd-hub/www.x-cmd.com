---
url: /ko/mod/gl/group.md
---
# x gl group

그룹 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | 모든 그룹 나열 |
| [x gl group info](#x-gl-group-info) | 그룹 정보 표시 |
| [x gl group create](#x-gl-group-create) | 그룹 생성 |
| [x gl group edit](#x-gl-group-edit) | 그룹 업데이트 |
| [x gl group rm](#x-gl-group-rm) | 그룹 삭제 |
| [x gl group member](#x-gl-group-member) | 그룹 멤버 관리 |
| [x gl group repo](#x-gl-group-repo) | 그룹 저장소 관리 |
| [x gl group mr](#x-gl-group-mr) | 그룹 머지 요청 나열 |
| [x gl group variable](#x-gl-group-variable) | 그룹 변수 관리 |


### x gl group ls

모든 그룹 나열


- **사용법**:

```sh
x gl group ls
```

### x gl group info

그룹 정보 표시


- **사용법**:

```sh
x gl group info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 또는 .id=&lt;group_id&gt; |


### x gl group create

그룹 생성


- **사용법**:

```sh
x gl group create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 그룹 이름 |


### x gl group edit

그룹 업데이트


- **사용법**:

```sh
x gl group edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 또는 .id=&lt;group_id&gt; |


### x gl group rm

그룹 삭제


- **사용법**:

```sh
x gl group rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 또는 .id=&lt;group_id&gt; |


### x gl group member

그룹 멤버 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | 그룹 멤버 나열 |
| [x gl group member info](#x-gl-group-member-info) | 그룹 멤버인 사용자 정보 표시 |
| [x gl group member add](#x-gl-group-member-add) | 그룹 멤버 추가 |
| [x gl group member edit](#x-gl-group-member-edit) | 그룹 멤버 업데이트 |
| [x gl group member rm](#x-gl-group-member-rm) | 그룹 멤버 삭제 |


### x gl group member ls

그룹 멤버 나열


- **사용법**:

```sh
x gl group member ls
```

### x gl group member info

그룹 멤버인 사용자 정보 표시


- **사용법**:

```sh
x gl group member info <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

그룹 멤버 추가


- **사용법**:

```sh
x gl group member add <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

그룹 멤버 업데이트


- **사용법**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

그룹 멤버 삭제


- **사용법**:

```sh
x gl group member rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

그룹 저장소 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | 모든 그룹 나열 |


### x gl group repo ls

모든 그룹 나열


- **사용법**:

```sh
x gl group repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | ID 또는 그룹 경로 |


### x gl group mr

그룹 머지 요청 나열


- **사용법**:

```sh
x gl group mr
```

### x gl group variable

그룹 변수 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | 그룹 변수 나열 |
| [x gl group variable info](#x-gl-group-variable-info) | 그룹 변수 정보 표시 |
| [x gl group variable create](#x-gl-group-variable-create) | 그룹 변수 생성 |
| [x gl group variable edit](#x-gl-group-variable-edit) | 그룹 변수 업데이트 |
| [x gl group variable rm](#x-gl-group-variable-rm) | 그룹 변수 삭제 |


### x gl group variable ls

그룹 변수 나열


- **사용법**:

```sh
x gl group variable ls
```

### x gl group variable info

그룹 변수 정보 표시


- **사용법**:

```sh
x gl group variable info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 변수의 키 |


### x gl group variable create

그룹 변수 생성


- **사용법**:

```sh
x gl group variable create
```

### x gl group variable edit

그룹 변수 업데이트


- **사용법**:

```sh
x gl group variable edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 변수의 키 |


### x gl group variable rm

그룹 변수 삭제


- **사용법**:

```sh
x gl group variable rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 변수의 키 |

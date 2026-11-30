---
url: /ko/mod/umami/me.md
---
# x umami me

현재 사용자 정보, 팀, 웹사이트 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami me ls](#x-umami-me-ls) | 사용자 정보, 팀 또는 웹사이트 가져오기 |


### x umami me ls

사용자 정보, 팀 또는 웹사이트 가져오기


- **예시**:

현재 사용자 정보 가져오기

```sh
x umami me ls --me
```

팀 목록 가져오기

```sh
x umami me ls --teams
```

웹사이트 목록 가져오기

```sh
x umami me ls --websites
```

사용자 정보를 JSON 형식으로 가져오기

```sh
x umami me ls --me --json
```

팀을 JSON 형식으로 가져오기

```sh
x umami me ls --teams --json
```

웹사이트를 JSON 형식으로 가져오기

```sh
x umami me ls --websites --json
```

- **사용법**:

```sh
x umami me ls
```
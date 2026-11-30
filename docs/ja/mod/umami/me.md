---
url: /ja/mod/umami/me.md
---
# x umami me

現在のユーザー情報、チーム、ウェブサイトを取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami me ls](#x-umami-me-ls) | ユーザー情報、チーム、またはウェブサイトを取得 |


### x umami me ls

ユーザー情報、チーム、またはウェブサイトを取得


- **使用例**:

現在のユーザー情報を取得

```sh
x umami me ls --me
```

チーム一覧を取得

```sh
x umami me ls --teams
```

ウェブサイト一覧を取得

```sh
x umami me ls --websites
```

ユーザー情報を JSON 形式で取得

```sh
x umami me ls --me --json
```

チームを JSON 形式で取得

```sh
x umami me ls --teams --json
```

ウェブサイトを JSON 形式で取得

```sh
x umami me ls --websites --json
```

- **使用方法**:

```sh
x umami me ls
```
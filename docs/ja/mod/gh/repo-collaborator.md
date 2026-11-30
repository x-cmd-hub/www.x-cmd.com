---
url: /ja/mod/gh/repo-collaborator.md
---
# x gh repo collaborator

リポジトリの共同作業者管理

## 使用例

&lt;owner&gt;/&lt;repo&gt; リポジトリの共同作業者を一覧表示する

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

&lt;user&gt; を &lt;org&gt;/&lt;repo&gt; の共同作業者に追加する (権限は push)

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | 対話型 UI でリポジトリの共同作業者を表示 |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | リポジトリの共同作業者を一覧表示する |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | リポジトリに共同作業者を追加する |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | リポジトリの共同作業者のロールを変更する |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | リポジトリから共同作業者を削除する |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | リポジトリの招待管理 |


### x gh repo collaborator ls

対話型 UI でリポジトリの共同作業者を表示


- **使用方法**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

リポジトリの共同作業者を一覧表示する


- **使用例**:

現在のユーザーのリポジトリの共同作業者を一覧表示する

```sh
x gh repo collaborator ll --repo <repo>
```

組織リポジトリ &lt;org_path&gt;/&lt;repo&gt; の共同作業者を一覧表示する

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **使用方法**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

リポジトリに共同作業者を追加する


- **使用例**:

&lt;user&gt; を &lt;org&gt;/&lt;repo&gt; の共同作業者に追加する (権限は push)

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログイン名 |
| `#n` | ユーザーのログイン名 |


### x gh repo collaborator edit

リポジトリの共同作業者のロールを変更する


- **使用例**:

&lt;org&gt;/&lt;repo&gt; の &lt;user&gt; の push 権限を変更する

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログイン名 |


### x gh repo collaborator rm

リポジトリから共同作業者を削除する


- **使用方法**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログイン名 |
| `#n` | ユーザーのログイン名 |


### x gh repo collaborator invitation

リポジトリの招待管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | リポジトリまたは現在のユーザーの招待を一覧表示する |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | リポジトリの招待権限を変更する |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | ユーザーの招待を承認する |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | ユーザーの招待を拒否する |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | リポジトリから送信された招待を取り消す |


### x gh repo collaborator invitation ls

リポジトリまたは現在のユーザーの招待を一覧表示する


- **使用方法**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

リポジトリの招待権限を変更する


- **使用方法**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 招待 ID (`x gh repo collaborator invitation ls` で取得) |


### x gh repo collaborator invitation accept

ユーザーの招待を承認する


- **使用方法**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 招待 ID (`x gh repo collaborator invitation ls` で取得) |
| `#n` | 招待 ID |


### x gh repo collaborator invitation rm

ユーザーの招待を拒否する


- **使用方法**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 招待 ID (`x gh repo collaborator invitation ls` で取得) |
| `#n` | 招待 ID |


### x gh repo collaborator invitation cancel

リポジトリから送信された招待を取り消す


- **使用方法**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 招待 ID (`x gh repo collaborator invitation ls` で取得) |
| `#n` | 招待 ID |

---
url: /ja/mod/repo/wt.md
---
# x repo wt

worktree を管理: 作成またはアタッチ（デフォルト）、明示的に create、一覧（ls）、削除（rm）。worktree のみを扱う薄いラッパーで、fetch も merge も行いません

## 使用例

デフォルト: feat/auth に作成またはアタッチ（存在しなければ HEAD から新規ブランチ、存在すればアタッチ）

```sh
x repo wt x-bash/repo feat/auth
```

worktree を一覧表示: bare + 標準 wt + 追加分

```sh
x repo wt ls x-bash/repo
```

git worktree remove による安全な削除。rm -rf を直接使わないでください

```sh
x repo wt rm x-bash/repo feat/auth
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | &lt;branch&gt; 上に &lt;id&gt; の worktree を作成します（明示的な形式）。デフォルトの x repo wt &lt;id&gt; &lt;branch&gt; と同じ意味です |
| [x repo wt ls](#x-repo-wt-ls) | &lt;id&gt; のすべての worktree を一覧表示（bare + 標準 wt + 追加分。bare 自体は git worktree list には現れません） |
| [x repo wt rm](#x-repo-wt-rm) | &lt;id&gt; 上にある &lt;branch&gt; の worktree を安全に削除します。git worktree remove を使い、bare の worktrees/ レジストリも同期されます。rm -rf を直接使わないでください |


### x repo wt create

&lt;branch&gt; 上に &lt;id&gt; の worktree を作成します（明示的な形式）。デフォルトの x repo wt &lt;id&gt; &lt;branch&gt; と同じ意味です


- **使用方法**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ id。/ を付けたあいまいなクエリを受け付けます |
| `#2` | worktree を作成またはアタッチするブランチ。存在しなければ HEAD から新規作成、存在すればアタッチします |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h` | create のヘルプを表示 |


### x repo wt ls

&lt;id&gt; のすべての worktree を一覧表示（bare + 標準 wt + 追加分。bare 自体は git worktree list には現れません）


- **使用方法**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ id。/ を付けたあいまいなクエリを受け付けます |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h` | ls のヘルプを表示 |


### x repo wt rm

&lt;id&gt; 上にある &lt;branch&gt; の worktree を安全に削除します。git worktree remove を使い、bare の worktrees/ レジストリも同期されます。rm -rf を直接使わないでください


- **使用方法**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ id。/ を付けたあいまいなクエリを受け付けます |
| `#2` | 削除する worktree のブランチ名。既存のアタッチ済み worktree と一致する必要があります。さもなくば git がエラーを返します |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h` | rm のヘルプを表示 |

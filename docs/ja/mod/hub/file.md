---
url: /ja/mod/hub/file.md
---
# x hub file

ファイル管理 — クラウドへのアップロード、ダウンロード、表示

## 使用例

クラウド上の現在のユーザーの &lt;path&gt; フォルダ内のすべてのファイルを一覧表示する

```sh
x hub file ls <path>
```

クラウド上のユーザー &lt;username&gt; の &lt;path&gt; ファイルの内容を表示する

```sh
x hub file cat [<username>:]<path>
```

https://example.com/example.txt のリンクをクラウドファイル me:demo に変換する

```sh
x hub file link https://example.com/example.txt demo
```

ローカルファイル &lt;local path&gt; をクラウド &lt;remote path&gt; にアップロードする

```sh
x hub file put <local path> <remote path>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | クラウド上の現在のユーザーの指定フォルダ内のすべてのファイルまたはディレクトリを一覧表示する（既定値はルートディレクトリ） |
| [x hub file ll](#x-hub-file-ll) | 現在のユーザーのクラウドの指定フォルダ内のすべてのファイルまたはディレクトリを一覧表示し、拡張ファイルメタデータをテーブル形式で表示する。 |
| [x hub file cat](#x-hub-file-cat) | クラウドファイルの内容を表示する |
| [x hub file put](#x-hub-file-put) | ファイルをクラウドにアップロードする（既定では非公開ファイル） |
| [x hub file get](#x-hub-file-get) | クラウドのファイルをローカルにダウンロードする（既定では現在のディレクトリ） |
| [x hub file link](#x-hub-file-link) | URL リンクをクラウドファイルに変換する |
| [x hub file which](#x-hub-file-which) | ローカルキャッシュからパスを取得して表示する（既定のキャッシュは 1 時間） |
| [x hub file rm](#x-hub-file-rm) | クラウドファイルを削除する |
| [x hub file update](#x-hub-file-update) | ローカルキャッシュファイルを更新する。 |


### x hub file ls

クラウド上の現在のユーザーの指定フォルダ内のすべてのファイルまたはディレクトリを一覧表示する（既定値はルートディレクトリ）


- **使用例**:

クラウド上の現在のユーザーの &lt;path&gt; フォルダ内のすべてのファイルまたはディレクトリを一覧表示する

```sh
x hub file ls <path>
```

クラウド上の現在のユーザーの &lt;path&gt; フォルダ内のすべてのファイルまたはディレクトリを再帰的に一覧表示し、拡張ファイルメタデータをテーブル形式で表示する

```sh
x hub file ls -R -l <path>
```

クラウド上の現在のユーザーのルートディレクトリ内のすべてのファイルまたはディレクトリを一覧表示し、拡張ファイルメタデータをテーブル形式で表示する

```sh
x hub file ls -l
```

- **使用方法**:

```sh
x hub file ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | フォルダパスを指定する |


### x hub file ll

現在のユーザーのクラウドの指定フォルダ内のすべてのファイルまたはディレクトリを一覧表示し、拡張ファイルメタデータをテーブル形式で表示する。


- **使用方法**:

```sh
x hub file ll
```

### x hub file cat

クラウドファイルの内容を表示する


- **使用方法**:

```sh
x hub file cat <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルパス |


### x hub file put

ファイルをクラウドにアップロードする（既定では非公開ファイル）


- **使用例**:

ローカルファイル example.txt をクラウド me:example.txt にアップロードし、公開ファイルに設定する

```sh
x hub file put --public example.txt
```

ローカルファイル example.txt をクラウド me:demo/example.txt にアップロードする

```sh
x hub file put example.txt demo/
```

ローカルファイル example.txt をクラウド me:demo にアップロードする

```sh
x hub file put example.txt demo
```

- **使用方法**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ローカルファイルパス |
| `#2` | クラウドファイルパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--force`, `-f` | ファイルが既に存在していても強制アップロードする |
| `--public` | 公開ファイルに設定する |


### x hub file get

クラウドのファイルをローカルにダウンロードする（既定では現在のディレクトリ）


- **使用例**:

クラウドファイル me:demo/example.txt をローカル example.txt にダウンロードする。ローカルパスを指定しない場合、既定値は現在のディレクトリ

```sh
x hub file download demo/example.txt
```

クラウドファイル me:demo/example.txt をローカル example.txt にダウンロードする

```sh
x hub file download demo/example.txt example.txt
```

クラウドファイル me:demo/example.txt をローカル /tmp/example.txt にダウンロードする。ローカルファイルが既に存在する場合は上書きされる

```sh
x hub file download -f demo/example.txt /tmp/
```

- **使用方法**:

```sh
x hub file get|download <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | クラウドファイルパス |
| `#2` | ローカルファイルパス |


### x hub file link

URL リンクをクラウドファイルに変換する


- **使用例**:

https://example.com/example.txt のリンクをクラウドファイル me:demo に変換する

```sh
x hub file link https://example.com/example.txt demo
```

- **使用方法**:

```sh
x hub file link <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | URL リンクを指定する（http/https に対応）<br>`http://` &#124; `https://` |
| `#2` | クラウドファイルパスを指定する |


### x hub file which

ローカルキャッシュからパスを取得して表示する（既定のキャッシュは 1 時間）


- **使用方法**:

```sh
x hub file which <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` |  |


### x hub file rm

クラウドファイルを削除する


- **使用方法**:

```sh
x hub file rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` |  |


### x hub file update

ローカルキャッシュファイルを更新する。


- **使用方法**:

```sh
x hub file update <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 更新が必要なファイル名。 |

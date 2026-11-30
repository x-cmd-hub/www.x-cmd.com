---
url: /ja/mod/tee.md
---
# x tee

コマンドを実行し、その出力を標準出力とファイルの両方に書き込みます。

従来のパイプ tee とは異なり、名前付きパイプ技法を使うことで

コマンドの終了コードと環境変数の変更を保持します。

## 使用例

例: ビルドしてログを記録する (CI 判定のために終了コードを保持)

```sh
x tee output.txt -- make build
```

例: ログ付きでデプロイする (失敗時に終了コードを取得できる)

```sh
x tee deploy.log -- ./deploy.sh
```

例: テストを実行して結果を保存する (失敗ステータスを保持)

```sh
x tee results.txt -- pytest tests/
```

例: 複数のコマンド (eval を使ってシェル演算子を囲む)

```sh
x tee -a build.log -- eval 'make clean && make'
```

例: stdout と stderr の両方をファイルにキャプチャする

```sh
x tee /tmp/build.log -- make 2>&1
```

## 使用方法

```sh
x tee
```
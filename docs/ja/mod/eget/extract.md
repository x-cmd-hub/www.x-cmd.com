---
url: /ja/mod/eget/extract.md
---
# x eget extract

ローカルアーカイブからバイナリを取り出す

## 使用例

カレントディレクトリに展開する

```sh
x eget extract ./rg-14.1.0.tar.gz
```

指定したディレクトリに展開する

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

名前の glob で特定のファイルを抽出する

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

アーカイブ内のすべてを展開する

```sh
x eget extract --all ./archive.tar.gz
```

## 使用方法

```sh
x eget extract
```
---
url: /ja/mod/termux/say.md
---
# x termux say

システムの音声エンジンを呼び出して指定したテキストを読み上げます。

## 使用例

入力したテキストを読み上げる

```sh
x termux say <read content>
```

入力したテキストを2倍速で読み上げる

```sh
x termux say -r 2 <read content>
```

読み上げ音の出力にメディアオーディオストリームを使用することを指定します。

```sh
x termux say -s MUSIC <read content>
```

## 使用方法

```sh
x termux say
```